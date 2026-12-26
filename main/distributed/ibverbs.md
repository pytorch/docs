# torch.distributed._ibverbs

Note

`torch.distributed._ibverbs` is experimental and subject to change.

`torch.distributed._ibverbs` provides low-level Python and C++ bindings to Linux
`libibverbs` (`libibverbs.so.1`) and `libmlx5` (`libmlx5.so.1`) for RDMA
communication and GPU-initiated queue driving.

Importing this module (in non-Windows builds with `USE_DISTRIBUTED=1`) is safe
on machines without RDMA hardware or `rdma-core` installed. Call
`is_available()` (and
`is_available()` for mlx5 direct verbs) to
check runtime availability, or
`unavailable_reason()` to inspect why loading
failed.

## Resource lifetime and errors

Every resource holds an intrusive reference to its parent
(`Context` -> `ProtectionDomain` / `CompletionQueue` -> `MemoryRegion` /
`QueuePair` -> `mlx5.ExportedQueue`). All resource classes support `close()` and
the `with` context-manager protocol:

- Calling `close()` on a parent while child resources remain open raises
`RuntimeError` (close children first, e.g. `ExportedQueue` -> `QueuePair` ->
`MemoryRegion` -> `ProtectionDomain` / `CompletionQueue` -> `Context`).
- Destructors release the GIL before invoking `libibverbs` teardown functions.
- Failed verbs calls raise `IbVerbsError`,
which inherits both `OSError` (preserving `errno`) and
`torch.distributed.DistNetworkError` (a `RuntimeError` subclass).
- Memory registrations do not retain the backing Python buffer or tensor; keep
the buffer alive until the `MemoryRegion`
is closed and peers have stopped accessing it. Always pass `mr.iova` (rather
than `mr.addr`) in work requests so host (`reg_mr`) and DMA-BUF
(`reg_dmabuf_mr`) regions behave uniformly.
- `DEFAULT_QP_ACCESS` and `DEFAULT_MR_ACCESS` enable remote read, write, and
atomic access. Use `torch.distributed._ibverbs` only on trusted networks and
exchange `QPInfo` and `rkey` values only with authorized peers; pass a
narrower `AccessFlags` mask to restrict
remote access.

## Example: Reliable Connected RDMA write

```
import time
import torch
from torch.distributed import _ibverbs as ibverbs

assert ibverbs.is_available(), ibverbs.unavailable_reason()
devices = ibverbs.get_device_list()
assert devices, "no RDMA devices found"
dev_name = devices[0].name
port = 1

with ibverbs.open_device(dev_name) as ctx:
 gid_index = ibverbs.default_gid_index(ctx, port)
 with ctx.alloc_pd() as pd, ctx.create_cq(16) as cq:
 src = torch.arange(16, dtype=torch.int32)
 dst = torch.zeros_like(src)
 rw = ibverbs.AccessFlags.LOCAL_WRITE | ibverbs.AccessFlags.REMOTE_WRITE
 with (
 pd.reg_mr(src.data_ptr(), src.nbytes, ibverbs.AccessFlags.LOCAL_WRITE) as src_mr,
 pd.reg_mr(dst.data_ptr(), dst.nbytes, rw) as dst_mr,
 pd.create_qp(cq, cq, max_send_wr=16, max_recv_wr=16) as qp_a,
 pd.create_qp(cq, cq, max_send_wr=16, max_recv_wr=16) as qp_b,
 ):
 qp_a.to_init(port, access=rw)
 qp_b.to_init(port, access=rw)
 # In multi-node setups, exchange QPInfo.to_bytes() plus remote MR
 # iova/rkey out-of-band across ranks.
 info_a = ibverbs.QPInfo.from_bytes(qp_a.local_info(port, gid_index).to_bytes())
 info_b = ibverbs.QPInfo.from_bytes(qp_b.local_info(port, gid_index).to_bytes())
 qp_a.to_rtr(info_b, gid_index)
 qp_b.to_rtr(info_a, gid_index)
 qp_a.to_rts()
 qp_b.to_rts()

 qp_a.post_write(
 wr_id=1,
 local_addr=src_mr.iova,
 length=src.nbytes,
 lkey=src_mr.lkey,
 remote_addr=dst_mr.iova,
 rkey=dst_mr.rkey,
 )
 deadline = time.monotonic() + 5.0
 wcs = []
 while not wcs and time.monotonic() < deadline:
 wcs = cq.poll()
 assert wcs and wcs[0].status == ibverbs.WCStatus.SUCCESS
 assert torch.equal(dst, src)
```

## API reference

torch.distributed._ibverbs.is_available() → [bool](https://docs.python.org/3/builtins/functions.html#bool)

Return `True` if `libibverbs.so.1` and its required symbols loaded.

Checks library loading only, not whether any RDMA device is present.

torch.distributed._ibverbs.unavailable_reason() → [str](https://docs.python.org/3/builtins/stdtypes.html#str)

Return the reason ibverbs is unavailable, or `""` when available.

torch.distributed._ibverbs.has_dmabuf() → [bool](https://docs.python.org/3/builtins/functions.html#bool)

Return `True` if `ibv_reg_dmabuf_mr@IBVERBS_1.12` resolved.

Checks symbol availability only; kernel and provider support are verified when
registering a DMA-BUF memory region.

torch.distributed._ibverbs.get_device_list() → [list](https://docs.python.org/3/builtins/stdtypes.html#list)[torch._C._distributed_ibverbs.Device]

Return a list of `Device` objects for RDMA devices visible to `libibverbs`.

torch.distributed._ibverbs.open_device(*name: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*) → torch._C._distributed_ibverbs.Context

Open an RDMA device by name and return its `Context`.

Parameters:

**name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - Device name as reported by `get_device_list()` (e.g. `"mlx5_0"`).

Returns:

Open device context.

Return type:

Context

Raises:

- [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) - If no ibverbs device matches `name`.
- **IbVerbsError** - If `ibv_open_device` fails.

torch.distributed._ibverbs.default_gid_index(*ctx*, *port=1*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/__init__.py#L209)

Return the index of the GID to use on `port` of `ctx`. A RoCE v2 GID
comes before a RoCE v1 GID, and a global GID before a link-local GID.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

torch.distributed._ibverbs.nearest_devices(*device=None*, *port=1*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/__init__.py#L235)

Return the names of the RDMA devices nearest to the CUDA `device`. Of
the devices with an active `port`, these are the ones on the NUMA node of
the GPU (all of them if none are) that have the fastest port rate.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]

*exception*torch.distributed._ibverbs.IbVerbsError

Raised when an ibverbs call fails; inherits OSError and carries errno.

torch.distributed._ibverbs.DEFAULT_QP_ACCESS*: AccessFlags*

Default `AccessFlags` bitmask for `QueuePair.to_init()`
(`LOCAL_WRITE | REMOTE_WRITE | REMOTE_READ | REMOTE_ATOMIC`).

torch.distributed._ibverbs.DEFAULT_MR_ACCESS*: AccessFlags*

Default `AccessFlags` bitmask for `ProtectionDomain.reg_mr()`
and `ProtectionDomain.reg_dmabuf_mr()`
(`DEFAULT_QP_ACCESS | AccessFlags.RELAXED_ORDERING`).

*class*torch.distributed._ibverbs.AccessFlags(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

Memory region and queue pair access flags (`ibv_access_flags`).

LOCAL_WRITE*= 1*

RELAXED_ORDERING*= 1048576*

REMOTE_ATOMIC*= 8*

REMOTE_READ*= 4*

REMOTE_WRITE*= 2*

*class*torch.distributed._ibverbs.QPState(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

Queue pair state machine values (`ibv_qp_state`).

ERR*= 6*

INIT*= 1*

RESET*= 0*

RTR*= 2*

RTS*= 3*

SQD*= 4*

SQE*= 5*

*class*torch.distributed._ibverbs.MTU(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

InfiniBand / RoCE path MTU encoding (`ibv_mtu`).

MTU_1024*= 3*

MTU_2048*= 4*

MTU_256*= 1*

MTU_4096*= 5*

MTU_512*= 2*

*class*torch.distributed._ibverbs.PortState(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

Logical port state (`ibv_port_state`).

ACTIVE*= 4*

ACTIVE_DEFER*= 5*

ARMED*= 3*

DOWN*= 1*

INIT*= 2*

NOP*= 0*

*class*torch.distributed._ibverbs.LinkLayer(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

Port link layer protocol (`IBV_LINK_LAYER_*`).

ETHERNET*= 2*

INFINIBAND*= 1*

UNSPECIFIED*= 0*

*class*torch.distributed._ibverbs.WCStatus(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

Work completion status codes (`ibv_wc_status`).

BAD_RESP_ERR*= 7*

FATAL_ERR*= 19*

GENERAL_ERR*= 21*

INV_EECN_ERR*= 17*

INV_EEC_STATE_ERR*= 18*

LOC_ACCESS_ERR*= 8*

LOC_EEC_OP_ERR*= 3*

LOC_LEN_ERR*= 1*

LOC_PROT_ERR*= 4*

LOC_QP_OP_ERR*= 2*

LOC_RDD_VIOL_ERR*= 14*

MW_BIND_ERR*= 6*

REM_ABORT_ERR*= 16*

REM_ACCESS_ERR*= 10*

REM_INV_RD_REQ_ERR*= 15*

REM_INV_REQ_ERR*= 9*

REM_OP_ERR*= 11*

RESP_TIMEOUT_ERR*= 20*

RETRY_EXC_ERR*= 12*

RNR_RETRY_EXC_ERR*= 13*

SUCCESS*= 0*

TM_ERR*= 22*

TM_RNDV_INCOMPLETE*= 23*

WR_FLUSH_ERR*= 5*

*class*torch.distributed._ibverbs.WCOpcode(*value*, *names=None*, ***, *module=None*, *qualname=None*, *type=None*, *start=1*, *boundary=None*)

Work completion operation codes (`ibv_wc_opcode`).

COMP_SWAP*= 3*

FETCH_ADD*= 4*

RDMA_READ*= 2*

RDMA_WRITE*= 1*

RECV*= 128*

RECV_RDMA_WITH_IMM*= 129*

SEND*= 0*

*class*torch.distributed._ibverbs.Device

Descriptor for an RDMA device returned by `get_device_list()`.

*property*guid

64-bit device node GUID in host byte order.

*property*name

Kernel ibverbs device name (e.g. `"mlx5_0"`).

open(*self: torch._C._distributed_ibverbs.Device*) → torch._C._distributed_ibverbs.Context

Open this device and return a `Context`.

*class*torch.distributed._ibverbs.DeviceAttr

Device capabilities returned by `Context.query_device()` (`ibv_device_attr`).

*property*atomic_cap

0=none, 1=HCA, 2=global).

Type:

Atomic operation support level (`ibv_atomic_cap`

*property*fw_ver

Device firmware version string.

*property*hw_ver

Hardware revision number.

*property*max_cq

Maximum number of supported completion queues.

*property*max_cqe

Maximum number of entries per completion queue.

*property*max_mr

Maximum number of supported memory regions.

*property*max_mr_size

Maximum contiguous memory region size in bytes.

*property*max_pd

Maximum number of supported protection domains.

*property*max_qp

Maximum number of supported queue pairs.

*property*max_qp_init_rd_atom

Maximum outgoing RDMA reads/atomics a QP can initiate.

*property*max_qp_rd_atom

Maximum incoming RDMA reads/atomics a QP can serve as responder.

*property*max_qp_wr

Maximum outstanding work requests per queue.

*property*max_sge

Maximum scatter/gather entries per work request.

*property*node_guid

64-bit node GUID from `ibv_device_attr.node_guid`.

*property*phys_port_cnt

Number of physical ports on the device (ports are numbered starting at 1).

*property*vendor_id

IEEE OUI vendor identifier.

*property*vendor_part_id

Vendor-assigned PCI device/part ID.

*class*torch.distributed._ibverbs.PortAttr

Port attributes returned by `Context.query_port()` (`ibv_port_attr`).

*property*active_mtu

Active link MTU as an `MTU` integer value.

*property*active_speed

Active link speed encoding from `ibv_port_attr.active_speed`.

*property*active_width

Active link width encoding from `ibv_port_attr.active_width`.

*property*gid_tbl_len

Number of entries in the port GID table.

*property*lid

16-bit InfiniBand Local Identifier (`0` on RoCE/Ethernet).

*property*link_layer

Link layer type as a `LinkLayer` integer value.

*property*max_msg_sz

Maximum message size in bytes.

*property*max_mtu

Maximum supported MTU as an `MTU` integer value.

*property*phys_state

Physical port state code from `ibv_port_attr.phys_state`.

*property*port_cap_flags

Bitmask of `ibv_port_cap_flags` supported by the port.

*property*state

Logical port state as a `PortState` integer value.

*class*torch.distributed._ibverbs.Context

Open `ibv_context` for an RDMA device.

Supports the context-manager protocol (`with open_device(...) as ctx:`).
Child resources hold a reference to their parent context; `close()` raises
`RuntimeError` while any child resource remains open.

alloc_pd(*self: torch._C._distributed_ibverbs.Context*) → torch._C._distributed_ibverbs.ProtectionDomain

Allocate a `ProtectionDomain` (`ibv_alloc_pd`) on this context.

close(*self: torch._C._distributed_ibverbs.Context*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Close the underlying `ibv_context`. Idempotent.

Raises:

- [**RuntimeError**](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) - If any child resource belonging to this context is still open.
- **IbVerbsError** - If `ibv_close_device` fails.

*property*closed

`True` if `close()` has been called.

create_cq(*self: torch._C._distributed_ibverbs.Context*, *cqe: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*) → torch._C._distributed_ibverbs.CompletionQueue

Create a `CompletionQueue` (`ibv_create_cq`).

Parameters:

**cqe** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Minimum number of completion queue entries (must be positive).
The provider may allocate more; check `CompletionQueue.cqe`.

Returns:

New completion queue.

Return type:

CompletionQueue

*property*name

Device name of this context (e.g. `"mlx5_0"`).

query_device(*self: torch._C._distributed_ibverbs.Context*) → torch._C._distributed_ibverbs.DeviceAttr

Query device capabilities (`ibv_query_device`) and return a `DeviceAttr`.

query_gid(*self: torch._C._distributed_ibverbs.Context*, *port: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *index: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*) → [bytes](https://docs.python.org/3/builtins/stdtypes.html#bytes)

Query a 16-byte Global Identifier (GID) table entry (`ibv_query_gid`).

Parameters:

- **port** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 1-based physical port number.
- **index** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Non-negative GID table index.

Returns:

16-byte GID.

Return type:

[bytes](https://docs.python.org/3/builtins/stdtypes.html#bytes)

query_port(*self: torch._C._distributed_ibverbs.Context*, *port: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*) → torch._C._distributed_ibverbs.PortAttr

Query attributes of a physical port (`ibv_query_port`).

Parameters:

**port** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 1-based physical port number.

Returns:

Port state, MTU, GID table length, LID, and link attributes.

Return type:

PortAttr

*class*torch.distributed._ibverbs.ProtectionDomain

RDMA protection domain (`ibv_pd`) scoping memory regions and queue pairs.

Supports the context-manager protocol. `close()` raises `RuntimeError`
while any child memory region or queue pair remains open.

close(*self: torch._C._distributed_ibverbs.ProtectionDomain*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Deallocate the `ibv_pd`. Idempotent.

Raises:

- [**RuntimeError**](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) - If any child memory region or queue pair is still open.
- **IbVerbsError** - If `ibv_dealloc_pd` fails.

*property*closed

`True` if `close()` has been called.

*property*context

Parent `Context` of this protection domain.

create_qp(*self: torch._C._distributed_ibverbs.ProtectionDomain*, *send_cq: torch._C._distributed_ibverbs.CompletionQueue*, *recv_cq: torch._C._distributed_ibverbs.CompletionQueue*, ***, *max_send_wr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 256*, *max_recv_wr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 256*, *max_send_sge: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 1*, *max_recv_sge: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 1*, *max_inline_data: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*) → torch._C._distributed_ibverbs.QueuePair

Create a Reliable Connected (`IBV_QPT_RC`) `QueuePair` in `QPState.RESET`.

Both completion queues must belong to this protection domain's `Context`
and may be the same object.

Parameters:

- **send_cq** (*CompletionQueue*) - Completion queue for send work requests.
- **recv_cq** (*CompletionQueue*) - Completion queue for receive work requests.
- **max_send_wr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Requested send queue capacity (default: `256`).
- **max_recv_wr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Requested receive queue capacity (default: `256`).
- **max_send_sge** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Max scatter/gather entries per send WQE (default: `1`).
- **max_recv_sge** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Max scatter/gather entries per receive WQE (default: `1`).
- **max_inline_data** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Max inline payload bytes per send WQE (default: `0`).

Returns:

New RC queue pair.

Return type:

QueuePair

reg_dmabuf_mr(*self: torch._C._distributed_ibverbs.ProtectionDomain*, *offset: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *length: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *iova: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *fd: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, ***, *access: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 1048591*) → torch._C._distributed_ibverbs.MemoryRegion

Register a DMA-BUF file descriptor range (`ibv_reg_dmabuf_mr`).

Requires `libibverbs` with `ibv_reg_dmabuf_mr@IBVERBS_1.12` (check symbol
availability with `has_dmabuf()`) as well as kernel and provider DMA-BUF
support. Does not take ownership of `fd`; close `fd` after registration
returns. Pass `mr.iova` (not `mr.addr`) in work requests.

Parameters:

- **offset** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Byte offset within the DMA-BUF.
- **length** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Positive length in bytes.
- **iova** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - I/O virtual address used by the NIC in work requests.
- **fd** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Non-negative DMA-BUF file descriptor.
- **access** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Bitmask of `AccessFlags` (default: `DEFAULT_MR_ACCESS`).

Returns:

Registered DMA-BUF memory region.

Return type:

MemoryRegion

reg_mr(*self: torch._C._distributed_ibverbs.ProtectionDomain*, *addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *length: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *access: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 1048591*) → torch._C._distributed_ibverbs.MemoryRegion

Register a host virtual address range with the NIC (`ibv_reg_mr`).

The caller must keep the backing memory alive until the returned
`MemoryRegion` is closed.

Parameters:

- **addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Start host virtual address (e.g. `tensor.data_ptr()`).
- **length** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Positive length in bytes.
- **access** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Bitmask of `AccessFlags` (default: `DEFAULT_MR_ACCESS`).

Returns:

Registered memory region.

Return type:

MemoryRegion

*class*torch.distributed._ibverbs.MemoryRegion

Registered RDMA memory region (`ibv_mr`).

Supports the context-manager protocol. Keep the underlying buffer alive
until `close()` completes and peers have stopped accessing it.

*property*addr

Raw `ibv_mr.addr` value (host address for `reg_mr`, DMA-BUF offset for `reg_dmabuf_mr`).

close(*self: torch._C._distributed_ibverbs.MemoryRegion*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Deregister the `ibv_mr` (`ibv_dereg_mr`). Idempotent.

*property*closed

`True` if `close()` has been called.

*property*iova

I/O virtual address to pass in work requests (local and remote).

Prefer `iova` over `addr`: for DMA-BUF registrations, `libibverbs`
stores the DMA-BUF offset in `addr` instead of the virtual address.

*property*length

Registered length in bytes.

*property*lkey

32-bit local memory key for local scatter/gather entries.

*property*rkey

32-bit remote memory key to share with peers for RDMA read/write/atomic ops.

*class*torch.distributed._ibverbs.CompletionQueue

RDMA completion queue (`ibv_cq`).

Supports the context-manager protocol. `close()` raises `RuntimeError`
while any queue pair referencing this CQ remains open.

close(*self: torch._C._distributed_ibverbs.CompletionQueue*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Destroy the `ibv_cq` (`ibv_destroy_cq`). Idempotent.

Raises:

- [**RuntimeError**](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) - If any queue pair using this CQ is still open.
- **IbVerbsError** - If `ibv_destroy_cq` fails.

*property*closed

`True` if `close()` has been called.

*property*cqe

Actual completion queue capacity allocated by the provider.

poll(*self: torch._C._distributed_ibverbs.CompletionQueue*, *max_entries: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 16*) → [list](https://docs.python.org/3/builtins/stdtypes.html#list)[torch._C._distributed_ibverbs.WorkCompletion]

Non-blocking poll for completed work requests (`ibv_poll_cq`).

Returns immediately with an empty list if no completions are ready.
`max_entries` is capped at `max(cq.cqe, 1)`.

Parameters:

**max_entries** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Positive maximum number of entries to retrieve (default: `16`).

Returns:

Polled completion entries (possibly empty).

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[WorkCompletion]

Raises:

- [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) - If `max_entries <= 0`.
- [**RuntimeError**](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) - If the CQ is closed or owned externally (e.g. exported via `mlx5`).
- **IbVerbsError** - If `ibv_poll_cq` reports a provider error.

*class*torch.distributed._ibverbs.WorkCompletion

Completion entry returned by `CompletionQueue.poll()` (`ibv_wc`).

When `status != WCStatus.SUCCESS`, only `wr_id`, `status`,
`vendor_err`, and `qp_num` are guaranteed valid by `ibv_poll_cq`;
`opcode`, `byte_len`, `imm_data`, and `wc_flags` are only valid on
a successful completion.

*property*byte_len

Number of bytes transferred (valid for successful receives and RDMA reads).

*property*imm_data

32-bit immediate value in host byte order when `status == WCStatus.SUCCESS` and `wc_flags & (1 << 1)` (`IBV_WC_WITH_IMM`) is set, else `0`.

*property*opcode

Operation type as a `WCOpcode` integer value (valid when `status == WCStatus.SUCCESS`).

*property*qp_num

Local queue pair number that produced this completion.

*property*status

Completion status as a `WCStatus` integer value (`0` = success).

*property*status_str

Human-readable status string from `ibv_wc_status_str`.

*property*vendor_err

Provider-specific error syndrome when `status != WCStatus.SUCCESS`.

*property*wc_flags

Bitmask of `ibv_wc_flags` (bit 1 = `IBV_WC_WITH_IMM`; valid when `status == WCStatus.SUCCESS`).

*property*wr_id

64-bit caller-assigned work request identifier.

*class*torch.distributed._ibverbs.QPInfo

Serializable endpoint descriptor exchanged between peers to connect RC queue pairs.

Constructed via `QueuePair.local_info()`, `from_bytes()`, or directly.
Supports value equality, hashing, and a fixed 28-byte big-endian wire format
(`!IIH16sBB`: `qp_num`, `psn`, `lid`, `gid`, `port`, `mtu`).

__init__(*self: torch._C._distributed_ibverbs.QPInfo*, *qp_num: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *psn: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *lid: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *gid: [bytes](https://docs.python.org/3/builtins/stdtypes.html#bytes)*, *port: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *mtu: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Create a validated `QPInfo`.

Parameters:

- **qp_num** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 24-bit queue pair number (`0` to `0xFFFFFF`).
- **psn** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 24-bit initial packet sequence number (`0` to `0xFFFFFF`).
- **lid** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 16-bit InfiniBand Local Identifier (`0` on RoCE).
- **gid** ([*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes)) - 16-byte Global Identifier.
- **port** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 1-based physical port number.
- **mtu** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Active port `MTU` value (`1` to `5`).

*static*from_bytes(*data: [bytes](https://docs.python.org/3/builtins/stdtypes.html#bytes)*) → torch._C._distributed_ibverbs.QPInfo

Deserialize and validate a `QPInfo` from 28 wire bytes produced by `to_bytes()`.

Parameters:

**data** ([*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes)) - 28-byte big-endian payload.

Returns:

Decoded endpoint descriptor.

Return type:

QPInfo

Raises:

[**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) - If length is not 28 or any field is out of range.

*property*gid

16-byte Global Identifier (`bytes`).

*property*lid

16-bit InfiniBand LID (`0` on RoCE).

*property*mtu

Port MTU as an `MTU` integer value (`1` to `5`).

*property*port

1-based physical port number.

*property*psn

24-bit initial packet sequence number.

*property*qp_num

24-bit queue pair number.

to_bytes(*self: torch._C._distributed_ibverbs.QPInfo*) → [bytes](https://docs.python.org/3/builtins/stdtypes.html#bytes)

Serialize to a 28-byte big-endian wire representation (`!IIH16sBB`).

*class*torch.distributed._ibverbs.QueuePair

Reliable Connected (RC) RDMA queue pair (`ibv_qp`).

Supports the context-manager protocol. Keeps its protection domain and
completion queues alive until closed.

close(*self: torch._C._distributed_ibverbs.QueuePair*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Destroy the `ibv_qp` (`ibv_destroy_qp`). Idempotent.

Raises:

- [**RuntimeError**](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) - If an external owner (e.g. `mlx5.ExportedQueue`) still holds its data path.
- **IbVerbsError** - If `ibv_destroy_qp` fails.

*property*closed

`True` if `close()` has been called.

local_info(*self: torch._C._distributed_ibverbs.QueuePair*, *port: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *gid_index: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *psn: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*) → torch._C._distributed_ibverbs.QPInfo

Build a `QPInfo` describing this queue pair to send to a remote peer.

Parameters:

- **port** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 1-based physical port number.
- **gid_index** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - GID table index on `port`.
- **psn** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 24-bit initial packet sequence number (`0` to `0xFFFFFF`, default: `0`).

Returns:

Local endpoint descriptor.

Return type:

QPInfo

post_fetch_add(*self: torch._C._distributed_ibverbs.QueuePair*, *wr_id: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *local_addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *lkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *remote_addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *rkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *add: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, ***, *signaled: [bool](https://docs.python.org/3/builtins/functions.html#bool) = True*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Post a 64-bit atomic Fetch-and-Add work request (`IBV_WR_ATOMIC_FETCH_AND_ADD`).

Writes the previous remote 64-bit value into `local_addr`.

Parameters:

- **wr_id** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 64-bit caller-chosen work request identifier.
- **local_addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local 8-byte destination IOVA.
- **lkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local memory region `lkey`.
- **remote_addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 8-byte-aligned remote target IOVA.
- **rkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Remote memory region `rkey`.
- **add** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 64-bit unsigned value to add atomically.
- **signaled** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - If `True` (default), request a send CQ completion.

post_read(*self: torch._C._distributed_ibverbs.QueuePair*, *wr_id: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *local_addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *length: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *lkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *remote_addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *rkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, ***, *signaled: [bool](https://docs.python.org/3/builtins/functions.html#bool) = True*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Post an RDMA Read work request (`IBV_WR_RDMA_READ`).

Parameters:

- **wr_id** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 64-bit caller-chosen work request identifier.
- **local_addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local destination IOVA.
- **length** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Positive transfer size in bytes.
- **lkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local memory region `lkey`.
- **remote_addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Remote source IOVA.
- **rkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Remote memory region `rkey`.
- **signaled** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - If `True` (default), request a send CQ completion.

post_recv(*self: torch._C._distributed_ibverbs.QueuePair*, *wr_id: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*, *length: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*, *lkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Post a receive work request (`ibv_post_recv`).

Required on the responder side to consume incoming `post_write(..., imm=...)`
operations. Pass `length=0` (the default) for a zero-SGE receive.

Parameters:

- **wr_id** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 64-bit caller-chosen work request identifier.
- **addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local buffer IOVA (ignored when `length == 0`).
- **length** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Receive buffer length in bytes (default: `0`).
- **lkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local memory region `lkey` (ignored when `length == 0`).

post_write(*self: torch._C._distributed_ibverbs.QueuePair*, *wr_id: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *local_addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *length: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *lkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *remote_addr: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, *rkey: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, ***, *imm: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) | [None](https://docs.python.org/3/builtins/constants.html#None) = None*, *signaled: [bool](https://docs.python.org/3/builtins/functions.html#bool) = True*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Post an RDMA Write (or Write with Immediate) work request (`ibv_post_send`).

Parameters:

- **wr_id** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 64-bit caller-chosen work request identifier.
- **local_addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local IOVA within a registered `MemoryRegion`.
- **length** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Transfer size in bytes (may be `0`).
- **lkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local memory region `lkey`.
- **remote_addr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Remote IOVA within the peer's `MemoryRegion`.
- **rkey** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Remote memory region `rkey`.
- **imm** ([*int*](https://docs.python.org/3/builtins/functions.html#int)*|**None*) - Optional 32-bit unsigned immediate value in host byte order.
When set, posts `IBV_WR_RDMA_WRITE_WITH_IMM` and consumes one remote receive WQE.
- **signaled** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - If `True` (default), request a send CQ completion.

*property*qp_num

24-bit local queue pair number assigned by the device.

*property*state

Current queue pair state queried via `ibv_query_qp`, as a `QPState` integer.

to_init(*self: torch._C._distributed_ibverbs.QueuePair*, *port: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 1*, ***, *access: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 15*, *pkey_index: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Transition the queue pair from `RESET` to `INIT` (`ibv_modify_qp`).

Parameters:

- **port** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 1-based physical port number (default: `1`).
- **access** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Bitmask of `AccessFlags` for permitted remote operations
(default: `DEFAULT_QP_ACCESS`).
- **pkey_index** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Partition key table index (default: `0`).

to_rtr(*self: torch._C._distributed_ibverbs.QueuePair*, *remote: torch._C._distributed_ibverbs.QPInfo*, *sgid_index: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex)*, ***, *mtu: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) | [None](https://docs.python.org/3/builtins/constants.html#None) = None*, *hop_limit: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 255*, *traffic_class: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*, *max_dest_rd_atomic: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) | [None](https://docs.python.org/3/builtins/constants.html#None) = None*, *min_rnr_timer: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 12*, *sl: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Transition the queue pair from `INIT` to `RTR` (Ready to Receive).

Parameters:

- **remote** (*QPInfo*) - Remote peer's `QPInfo`.
- **sgid_index** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Local GID table index on the bound port.
- **mtu** ([*int*](https://docs.python.org/3/builtins/functions.html#int)*|**None*) - Path `MTU` value (`1` to `5`).
`None` selects `min(local_active_mtu, remote.mtu)`.
- **hop_limit** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - GRH / IPv6 hop limit (`0` to `255`, default: `255`).
- **traffic_class** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - RoCE / GRH traffic class (DSCP+ECN byte, `0` to `255`, default: `0`).
- **max_dest_rd_atomic** ([*int*](https://docs.python.org/3/builtins/functions.html#int)*|**None*) - Max incoming RDMA reads/atomics handled as responder.
`None` uses the local device's `max_qp_rd_atom` (clamped to `255`).
- **min_rnr_timer** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 5-bit InfiniBand minimum RNR NAK timer code (`0` to `31`,
`ibv_qp_attr.min_rnr_timer`). Encodes the delay a peer waits after receiving
an RNR NAK before retrying: `0` = 655.36 ms, `1` = 0.01 ms,
`12` = 0.32 ms (default), `31` = 491.52 ms.
- **sl** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 4-bit InfiniBand Service Level (`0` to `15`, default: `0`).

to_rts(*self: torch._C._distributed_ibverbs.QueuePair*, *psn: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 0*, ***, *timeout: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 14*, *retry_cnt: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 7*, *rnr_retry: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) = 7*, *max_rd_atomic: [SupportsInt](https://docs.python.org/3/library/typing.html#typing.SupportsInt) | [SupportsIndex](https://docs.python.org/3/library/typing.html#typing.SupportsIndex) | [None](https://docs.python.org/3/builtins/constants.html#None) = None*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Transition the queue pair from `RTR` to `RTS` (Ready to Send).

Parameters:

- **psn** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 24-bit starting send-queue PSN (`0` to `0xFFFFFF`, default: `0`).
Must match the `psn` advertised to the peer in `local_info()`.
- **timeout** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 5-bit InfiniBand local ACK timeout exponent (`0` to `31`,
`ibv_qp_attr.timeout`). `0` means infinite timeout; `1` to `31`
specify `4.096 us * 2**timeout` (default `14` is ~67.1 ms; `18` is ~1.07 s).
- **retry_cnt** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 3-bit transport retry count (`0` to `7`, default: `7`)
on ACK timeout or sequence errors before entering error state.
- **rnr_retry** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 3-bit Receiver Not Ready (RNR) retry count (`0` to `7`,
default: `7`). `0` to `6` specify a finite count; `7` means infinite retries.
- **max_rd_atomic** ([*int*](https://docs.python.org/3/builtins/functions.html#int)*|**None*) - Max outstanding RDMA reads/atomics initiated by this QP.
`None` uses the local device's `max_qp_init_rd_atom` (clamped to `255`).

## torch.distributed._ibverbs.mlx5

`torch.distributed._ibverbs.mlx5` exposes Mellanox/NVIDIA `libmlx5` queue
internals so device code (such as a CUDA kernel) can write WQEs, ring the
doorbell, and poll CQEs directly without host involvement.

- `export_queue()` permanently hands off a
queue pair's data path and returns host addresses in an
`ExportedQueue`. A queue pair can be
exported at most once, must not have had host work requests posted on its CQs,
and its CQs cannot be shared with any other queue pair. Host `post_*` / `poll`
calls on the exported QP and its CQs raise `RuntimeError` (including after
`ExportedQueue.close()`), and `qp.close()` fails until the export closes.
- `map_queues()` requires the
`cuda.bindings` package (from `cuda-python`). It exports a batch of queue
pairs on a context, registers their queue/doorbell pages and UAR doorbell
registers with CUDA, initializes CQE owner bits, and pre-posts receive WQEs.
Map all queue pairs of a context in a single call (doorbell records share
pages, and CUDA registers each page only once). Keep the returned
`GpuQueues` alive and synchronize any
CUDA streams using the queues before calling `GpuQueues.close()`.
- `libmlx5` alternates between two BlueFlame buffers per doorbell (`bf_reg` /
`bf_size`); set `MLX5_SHUT_UP_BF=1` before opening the device if host-driven
and GPU-driven queue pairs share a UAR on the same context so both sides use
the 8-byte doorbell register.

```
import torch
from torch.distributed import _ibverbs as ibverbs
from torch.distributed._ibverbs import mlx5

assert ibverbs.is_available() and mlx5.is_available(), mlx5.unavailable_reason()
devices = ibverbs.get_device_list()
assert devices, "no RDMA devices found"
dev_name = devices[0].name
port = 1

with ibverbs.open_device(dev_name) as ctx:
 assert mlx5.is_supported(ctx)
 with ctx.alloc_pd() as pd, ctx.create_cq(512) as cq, pd.create_qp(cq, cq) as qp:
 qp.to_init(port)
 # Call map_queues() before to_rtr() / to_rts() when peers may begin
 # sending immediately.
 with mlx5.map_queues([qp], device=0) as gpu:
 q = gpu.queues[0]
 # Transition qp through to_rtr / to_rts, pass q.sq_buf, q.sq_dbrec,
 # q.bf_reg, q.send_cq.buf, etc. to a GPU kernel, and synchronize
 # before exiting the context manager.
 torch.cuda.synchronize()
```

torch.distributed._ibverbs.mlx5.is_available() → [bool](https://docs.python.org/3/builtins/functions.html#bool)

Return `True` if `libibverbs` and `libmlx5.so.1` loaded with required symbols.

torch.distributed._ibverbs.mlx5.unavailable_reason() → [str](https://docs.python.org/3/builtins/stdtypes.html#str)

Return the reason mlx5 direct verbs is unavailable, or `""` when available.

torch.distributed._ibverbs.mlx5.is_supported(*ctx: torch._C._distributed_ibverbs.Context*) → [bool](https://docs.python.org/3/builtins/functions.html#bool)

Return `True` if `ctx` is backed by the `mlx5` provider (`mlx5dv_is_supported`).

Parameters:

**ctx** (*Context*) - Open ibverbs device context.

torch.distributed._ibverbs.mlx5.export_queue(*qp: torch._C._distributed_ibverbs.QueuePair*) → torch._C._distributed_ibverbs_mlx5.ExportedQueue

Hand off the send/receive queues and CQs of `qp` for external (e.g. GPU) access.

Calls `mlx5dv_init_obj` to query the raw host ring, doorbell record, and
UAR/BlueFlame doorbell register addresses. Exporting permanently takes the host
data path: host `post_*` and `poll` calls on `qp` and its CQs raise
`RuntimeError` and no other QP may use those CQs (even after the export closes).
`qp.close()` fails until the returned `ExportedQueue` is closed or
garbage-collected; keep the returned handle alive until every external user
(e.g. GPU kernel) has finished referencing its exported addresses.

Parameters:

**qp** (*QueuePair*) - Unused mlx5 RC queue pair with exclusive CQs.

Returns:

Handle owning the exported data path and host queue addresses.

Return type:

ExportedQueue

torch.distributed._ibverbs.mlx5.map_queues(*qps*, *device=None*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/mlx5.py#L272)

Export the queues of `qps` (see `export_queue()`) and give them to
kernels on the CUDA `device` (`None` uses the current CUDA device).

This registers the queues and doorbell records with CUDA, and the
doorbell register pages as I/O memory. It sets each CQE to an invalid
opcode with owner bit 1, so a kernel that polls entry `i` for owner bit
`(i // cqe_cnt) & 1` finds no completion before the device writes one.
It posts `rq_wqe_cnt` receives with no scatter entries. A kernel posts a
receive again with an increment of the receive doorbell record.

Map all queue pairs of a context in one call. Call before transitioning
queue pairs to RTR if peers may begin sending immediately. The doorbell
records of a context share pages, and CUDA registers a page only once. If
the call fails, it closes the exports that it made, and the host still
cannot use those queue pairs.

Return type:

*GpuQueues*

*class*torch.distributed._ibverbs.mlx5.CqInfo

Host ring addresses and geometry of an exported mlx5 completion queue.

*property*buf

Host virtual address of the CQE ring buffer.

*property*cqe_cnt

Number of CQE slots in the ring.

*property*cqe_size

Size of each CQE slot in bytes (typically 64).

*property*cqn

Hardware completion queue number.

*property*dbrec

Host virtual address of the 32-bit big-endian CQ doorbell record.

*class*torch.distributed._ibverbs.mlx5.ExportedQueue

Handle to an exported mlx5 queue pair's host rings, doorbell records, and UAR doorbell.

Returned by `export_queue()`. Supports the context-manager protocol.
Destroying or garbage-collecting this object automatically calls `close()`
and releases the hold on the underlying `QueuePair`,
so callers must keep the `ExportedQueue` alive until all external users
(e.g. GPU kernels) have finished referencing its exported addresses, and close
it before closing the queue pair.

*property*bf_reg

Host virtual address of the UAR doorbell / BlueFlame register.

*property*bf_size

BlueFlame buffer size in bytes, or `0` for a plain doorbell register.

close(*self: torch._C._distributed_ibverbs_mlx5.ExportedQueue*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Release the external hold on the queue pair so `qp.close()` may proceed. Idempotent.

*property*closed

`True` if `close()` has been called.

init_rings(*self: torch._C._distributed_ibverbs_mlx5.ExportedQueue*, ***, *post_empty_receives: [bool](https://docs.python.org/3/builtins/functions.html#bool) = True*) → [None](https://docs.python.org/3/builtins/constants.html#None)

Initialize exported CQ and RQ rings in host memory for GPU-driven use.

Call once before posting any work requests or consuming completions. Sets every
CQE opcode/owner byte in `send_cq` (and `recv_cq` if distinct) to invalid
with owner bit `1` and release-stores `0` to each CQ doorbell record. When
`post_empty_receives` is `True` and `rq_wqe_cnt > 0`, fills all receive
WQE slots with `MLX5_INVALID_LKEY` (zero-length scatter list) and
release-stores `rq_wqe_cnt` to `rq_dbrec`.

Parameters:

**post_empty_receives** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - Whether to pre-post empty receive WQEs when
`rq_wqe_cnt > 0` (default: `True`).

*property*qpn

24-bit hardware queue pair number.

*property*recv_cq

`CqInfo` for the receive completion queue.

*property*rq_buf

Host virtual address of the receive queue WQE ring.

*property*rq_dbrec

Host virtual address of the 32-bit big-endian receive doorbell record.

*property*rq_stride

Receive queue WQE stride in bytes.

*property*rq_wqe_cnt

Number of WQE slots in the receive queue ring.

*property*send_cq

`CqInfo` for the send completion queue.

*property*sq_buf

Host virtual address of the send queue WQE ring.

*property*sq_dbrec

Host virtual address of the 32-bit big-endian send doorbell record.

*property*sq_stride

Send queue WQEBB stride in bytes (typically 64).

*property*sq_wqe_cnt

Number of WQEBB slots in the send queue ring.

*class*torch.distributed._ibverbs.mlx5.GpuCq(*buf*, *dbrec*, *cqe_cnt*, *cqe_size*, *cqn*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/mlx5.py#L78)

Device-accessible addresses and geometry of a mapped mlx5 completion queue.

Variables:

- **buf** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the CQE ring buffer.
- **dbrec** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the 32-bit big-endian CQ doorbell record.
- **cqe_cnt** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Number of CQE slots in the ring.
- **cqe_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Size of each CQE slot in bytes.
- **cqn** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Hardware completion queue number.

*class*torch.distributed._ibverbs.mlx5.GpuQueue(*qpn*, *sq_buf*, *sq_wqe_cnt*, *sq_stride*, *rq_buf*, *rq_wqe_cnt*, *rq_stride*, *sq_dbrec*, *rq_dbrec*, *bf_reg*, *bf_size*, *send_cq*, *recv_cq*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/mlx5.py#L97)

The fields of `ExportedQueue`, mapped to CUDA device addresses.

Device pointers are valid only while the owning `GpuQueues` remains
open.

Variables:

- **qpn** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - 24-bit hardware queue pair number.
- **sq_buf** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the send queue WQE ring (`0` if unused).
- **sq_wqe_cnt** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Number of send queue WQEBB slots.
- **sq_stride** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Send queue WQEBB stride in bytes.
- **rq_buf** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the receive queue WQE ring (`0` if unused).
- **rq_wqe_cnt** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Number of receive queue WQE slots.
- **rq_stride** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Receive queue WQE stride in bytes.
- **sq_dbrec** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the 32-bit big-endian send doorbell record.
- **rq_dbrec** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the 32-bit big-endian receive doorbell record.
- **bf_reg** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - CUDA device pointer to the UAR doorbell / BlueFlame register.
- **bf_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - BlueFlame buffer size in bytes, or `0` for a plain doorbell.
- **send_cq** (*torch.distributed._ibverbs.mlx5.GpuCq*) - Mapped `GpuCq` for the send completion queue.
- **recv_cq** (*torch.distributed._ibverbs.mlx5.GpuCq*) - Mapped `GpuCq` for the receive completion queue.

*class*torch.distributed._ibverbs.mlx5.GpuQueues[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/mlx5.py#L135)

The exported queues and their CUDA registrations that let kernels use
them. Make one with `map_queues()`. Close it after the kernels that use
the queues and before the queue pairs.

Destroying or garbage-collecting this object automatically calls
`close()` without synchronizing GPU streams, so callers must keep the
`GpuQueues` alive until all kernels using its queues have finished.

Variables:

**queues** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[**GpuQueue**]*) - Mapped `GpuQueue` descriptors in the
same order as `qps` passed to `map_queues()`.

close()[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/distributed/_ibverbs/mlx5.py#L188)

Unregister CUDA mappings and close the exported queues.

Does not synchronize running GPU kernels; synchronize any CUDA streams
using these queues before calling `close()`. Always closes all
exported queues, releases the retained CUDA primary context, and marks
this handle closed even if a CUDA unregistration call fails (re-raising
the first error afterward).

*property*closed*: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

`True` if `close()` has been called.