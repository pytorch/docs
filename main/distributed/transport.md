# One-sided tensor transports (experimental)

`torch.distributed._transport` moves registered tensor byte ranges between
independently managed workers. It does not require a process group, global rank
assignment, or matching receives.

An endpoint may connect to multiple peers; remote descriptors identify their
peer. Exchange `bind()` bytes and remote memory descriptors through a trusted
application control plane, or connect peers by rank through a trusted Store with
`Transport.connect_rank`. Exchange descriptors only with authorized peers. A write copies from a local view to the remote base; a read
copies from the remote base to a writable local view. Offsets and lengths are bytes;
shape and dtype agreement is the application's responsibility.

Synchronous reads/writes, including `read_batch`/`write_batch`, return zero;
`async_op=True` returns [`torch.distributed.Work`](../distributed.html#torch.distributed.Work). Successful completion means
the transfer completed, not that the remote application consumed or acknowledged
the data. Asyncio callers can use `read_async`, `write_async`, `read_batch_async`,
`write_batch_async`, or `wait_all`. Registration remains valid
until unregistration or close, and tensors must not be resized or have their storage replaced.

A batch transfers a sequence of `(local view, remote buffer)` pairs as one
operation. Pairs may name different peers and complete in any order;
zero-length pairs are validated but not transferred. The built-in backends
check every pair before starting any, so invalid buffers, unconnected peers,
oversized views, and inactive registrations raise with nothing in flight. A
batch is not atomic: its Work completes once every transfer is terminal and fails if any
transfer failed, leaving every destination range unspecified. A transfer can
still fail to start after others have, for example if the backend rejects it or
memory is concurrently unregistered; the Work waits for the started transfers
to settle before reporting the error (backend failure and buffer-pinning rules
still apply). `timeout` bounds the wait for the whole batch, including,
for `read_batch_async`/`write_batch_async`, time spent waiting for an executor
thread. No transfer starts once the deadline has passed; the batch fails with
`TimeoutError` after any started transfers settle.

Backends that support reusable request handles (such as NIXL) implement
`prepare_write_batch` and `prepare_read_batch`, returning a `Batch`
handle that can be passed repeatedly to `write_batch`/`write_batch_async` or
`read_batch`/`read_batch_async`; other backends raise `NotImplementedError`.
At most one submission may be in flight per `Batch` (after a wait timeout the
batch stays busy until its transfers settle), and a failed transfer invalidates
the batch (prepare a new batch after failure). Wait for any in-flight
submission before unregistering a referenced local registration; unregistering
while a submission is in flight raises `RuntimeError`. Backend resources are
released automatically when the batch is garbage collected, when a referenced
local registration is unregistered while idle (invalidating the batch), or when
the transport closes.

Ordinary reads and writes are not ordered on CUDA streams. The API does not
provide tracing. Views and remote buffers support `slice(offset, length)`
and step-1 `[a:b]` byte ranges. Like Python sequences, `[a:b]` counts negative
bounds from the end and clamps out-of-range ones, while `slice` raises; a
transfer of a clamped view copies fewer bytes. Non-slice keys raise `TypeError`
and steps other than 1 raise `ValueError`. A remote slice does not
restrict the peer's access to the rest of the registration. Descriptor classes define explicit
`serialize()`/`deserialize()` methods.
The built-in backends declare their fields in a versioned JSON envelope; binary
metadata is base64-encoded. Unknown fields, versions, backends, and invalid field
types are rejected. Tensor contents and native handles are never serialized.

torch.distributed._transport.new_transport(*backend*, *device=None*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_registry.py#L72)

Construct a one-sided transport, optionally restricting tensor devices.

Parameters:

- **backend** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - Name registered with `register_transport` or an installed
`torch.distributed.transports` entry point.
- **device** ([*torch.device*](../tensor_attributes.html#torch.device)*|*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*|**None*) - Optional CPU/CUDA device restriction; otherwise infer each tensor's
device at registration.
- ****kwargs** (*Any*) - Options forwarded to the selected backend's constructor.
Backend modules are imported only when selected.

Return type:

Transport

Example:

```
import torch
from torch.distributed._transport import new_transport

backend = "my_backend" # An installed or process-registered backend.

# Both endpoints are shown locally. Across processes, exchange bind()
# results and remote descriptors through your application's control plane.
with (
 new_transport(backend, "cpu") as trainer,
 new_transport(backend, "cpu") as replica,
):
 trainer_url, replica_url = trainer.bind(), replica.bind()
 trainer.connect(replica_url)
 replica.connect(trainer_url)
 weights = torch.arange(8, dtype=torch.float32)
 received = torch.empty_like(weights)
 source = trainer.register_memory(weights)
 target = replica.register_memory(received)
 descriptor = target.to_remote_buffer()
 # Exchange these bytes through the application control plane.
 remote = trainer.deserialize_remote_buffer(descriptor.serialize())
 work = trainer.write(source.to_view(), remote, async_op=True)
 work.wait()
 torch.testing.assert_close(received, weights)
 # Coordinate with peers before closing either endpoint.

# Inside an asyncio application, after registration and metadata exchange:
async def push_weights(trainer, source, remote):
 await trainer.write_async(source.to_view(), remote, timeout=30.0)
 # Coordinate with peers before cleanup; cancellation does not cancel DMA.
 await trainer.close_async(timeout=30.0)
```

*class*torch.distributed._transport.Transport(*device=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L270)

Base class for one-sided tensor transports.

`read` and `write` return zero on synchronous success. With
`async_op=True`, they return a [`torch.distributed.Work`](../distributed.html#torch.distributed.Work) whose
`wait` blocks until completion and propagates transfer errors.
`is_completed` includes failed operations. Work futures resolve to an
empty list on success.

`read_async` and `write_async` are asyncio coroutines. Cancellation or
timeout may leave transfers pending. `wait_all` awaits their completion
futures without blocking the event loop.

`write_batch` and `read_batch` transfer a sequence of `(local view,
remote buffer)` pairs as one operation, returning zero or one Work like
`write`/`read`. The built-in backends check every pair before starting
any, so a pair with the wrong buffer type, an unconnected peer, a view
larger than the remote buffer, or an inactive registration raises with
nothing in flight. Pairs may name different peers and complete in any order;
zero-length pairs are skipped. A batch is not atomic: the Work completes
only once every transfer is terminal and fails if any transfer failed, in
which case the contents of every destination range are unspecified. A
transfer can still fail to start after others have, for example if the
backend rejects it or memory is concurrently unregistered; the Work then
waits for the started transfers and fails with that error. `timeout` bounds the wait for the
whole batch, and no transfer starts once it has passed: the batch raises
`TimeoutError`, or fails its Work with it after the started transfers
finish. For `read_batch_async`/`write_batch_async` it also covers time
spent waiting for an executor thread.

Operations use byte ranges, not tensor shapes or dtypes. An endpoint may
connect to multiple peers, and remote descriptors identify their peer. No
process group, ranks, or matching receives are needed.
Exchange connection bytes and remote descriptors through a trusted control
plane. Registration is valid until unregistration or close, including after bind/connect.

`timeout` is a nonnegative, finite number of seconds; `None` selects the
backend default. A timeout bounds the caller's wait, not the transfer's
lifetime: it does not cancel DMA. Pending work retains its local buffers.
After a timeout, wait for the Work or successfully close the transport before
reusing buffers. A timed-out close rejects new operations but retains resources
until close is retried successfully.
Independent transfers may overlap; wait before submitting dependent or
overlapping reads/writes. There is no implicit completion ordering.

Never resize, replace storage, or modify buffers while registered/exposed to
a peer. The application must coordinate remote access and notify peers before
unregistering memory or closing; local completion does not establish that a peer has stopped accessing
this endpoint. Descriptors are invalid after unregistration or their owner closes.

`read_stream` and `write_stream` order transfers on the current CUDA or
XPU stream: the transfer starts after prior work on the stream, and later
work waits for it to complete. They return after enqueueing. On CUDA no
kernel runs while the transfer is in flight, and transfers can be captured
in CUDA graphs. XPU transfers cannot be captured, and pending transfers on
different XPU streams of a process run one at a time. Transfer failures
terminate the process, since consumers may already be enqueued. Ordinary
`read` and `write` do not interact with streams.

Backends with a nonzero `max_notification_size` exchange small byte
messages with peers. `send_notification` sends one to a connected peer;
`notification=` on `write`/`read` sends one to the remote buffer's
peer once the transfer succeeds, so a written range is visible in the
destination's host memory when its notification arrives. Receivers see
messages from all senders, including peers they never connected to.
Messages are not duplicated or ordered with each other or with unrelated
transfers. A successful send does not guarantee delivery: backends may drop
messages a receiver leaves undrained (see each backend). Peer ids are
asserted by the sender, not authenticated. Storage transfers reject
notifications with `ValueError`; backends make this check before raising
`NotImplementedError` for unsupported notifications.

*abstract*bind(***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L360)

Bind the endpoint and return its opaque connection URL.

Implementations must support repeated calls on an open transport,
returning its current connection bytes; `connect_rank` binds on each
call.

Return type:

[bytes](https://docs.python.org/3/builtins/stdtypes.html#bytes)

*abstract*close(***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L1006)

Drain outstanding operations and release transport resources.

*async*close_async(***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L1010)

Await cleanup when supported by the backend.

Unlike `close`, this must not block the event loop while waiting for
transfers. Blocking prototype backends do not implement this method.

*abstract*connect(*peer_url*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L369)

Connect to a bound peer and return zero on success.

Connecting to additional peers keeps existing connections; reconnecting
with the same connection bytes is a no-op. There is no per-peer
disconnect; `close` releases all peers. Transfers to descriptors naming
an unconnected peer raise `ValueError`.

Peers are addressed by opaque connection bytes; `connect_rank`
exchanges them through a Store by rank.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

connect_rank(*peer_rank*, ***, *store=None*, *rank=None*, *tag*, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L382)

Connect to the peer identified by `peer_rank` through a Store.

Both peers call this with each other's identity. It binds, exchanges
connection bytes through the Store, connects, and returns zero on
success. It blocks until the peer makes the matching call or a timeout
expires.

Parameters:

- **peer_rank** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Nonnegative integer identifying the peer in this Store namespace.
- **store** ([*Store*](../distributed.html#torch.distributed.Store)*|**None*) - Trusted rendezvous Store, such as `torch.distributed.TCPStore`;
defaults to the default process group's Store. No collectives are
performed. `bind()` bytes may describe registered memory, such
as NIXL agent metadata; each peer deletes the peer bytes it reads,
best effort. Per-pair attempt counters persist, as can endpoint
bytes and small markers after timeouts and other failures. The
Store must implement an atomic `compare_set`.
- **rank** ([*int*](https://docs.python.org/3/builtins/functions.html#int)*|**None*) - Local identity; defaults to `torch.distributed.get_rank()`. An
explicit override requires no initialized process group. Identities
need not be contiguous, but must be distinct for the two peers.
- **tag** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - Rendezvous namespace; both peers must pass the same tag. Use
a distinct tag for each component connecting the same rank pair.
- **timeout** ([*float*](https://docs.python.org/3/builtins/functions.html#float)*|*[*timedelta*](https://docs.python.org/3/library/datetime.html#datetime.timedelta)*|**None*) - Timeout for each of bind, the Store wait, and connect, in
seconds or as a `timedelta`, from 1 ms to about 24.8 days (Store
waits use 32-bit milliseconds). `None` uses the transport's
default timeout, such as NIXL's constructor `timeout`, which must
then be in this range. Without one, the backend's and the Store's
timeouts apply; with `store=None`, the wait then holds the
default Store's client, shared with the default process group, for
up to the Store's timeout.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

Calls are matched in order per rank pair and tag: the Nth call on each
peer connects to the other's Nth call, including calls that failed after
validating their arguments. When connecting to several peers, call in a
consistent order on all ranks, such as ascending peer rank, or from
separate threads if the backend's `bind` and `connect` are
thread-safe, as NIXL's are. Give each thread its own Store client, such
as `store.clone()`: a `TCPStore` client blocks other calls while it
waits, and `store=None` shares the default Store's client. Cyclic
waits time out. A call whose wait fails, such as by timing out, claims
the peer's slot, so the peer's matching call fails too, unless the peer
already published and both proceed. Other failures, such as in
`connect`, do not imply that the peer's call failed.

*abstract*connected()[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L493)

Return whether the endpoint is connected to any peer.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

deserialize_remote_buffer(*data*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L578)

Reconstruct a remote buffer descriptor from `RemoteBuffer.serialize()` bytes.

Decoders validate their schema and version without executing code or
importing classes named by the payload. Raises `TypeError` if `data`
is not `bytes`, `ValueError` if malformed or for another backend,
and `NotImplementedError` if unsupported by this transport.

Return type:

*RemoteBuffer*

max_notification_size()[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L502)

Return the largest notification payload in bytes; 0 if unsupported.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

*property*peer_id*: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

This endpoint's id, as peers see it in notifications and descriptors.

prepare_read_batch(*transfers*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L723)

Prepare a read batch for repeated submission when supported.

See `prepare_write_batch()` for validation, `timeout`, and
lifetime semantics. Raises `NotImplementedError` on backends without
prepared-batch support.

Return type:

Batch

prepare_write_batch(*transfers*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L704)

Prepare a write batch for repeated submission when supported.

Validates every `(local_view, remote_buffer)` pair up front and
bounds preparation by `timeout` (`None` uses the transport default).
At most one submission may be in flight per returned `Batch`
(after a wait timeout it stays busy until its transfers settle), and a
failed transfer invalidates it. Raises `NotImplementedError` on
backends without prepared-batch support.

Return type:

Batch

*abstract*read(*local_buffer*, *remote_buffer*, ***, *async_op=False*, *timeout=None*, *notification=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L645)

Read into a local view; return Work for async_op=True, otherwise zero.

A `notification` is sent to the source after the read succeeds; the
transfer completes once it has been sent. Storage transfers reject
notifications with `ValueError`.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int) | [*Work*](../distributed.html#torch.distributed.Work)

*async*read_async(*local_buffer*, *remote_buffer*, ***, *timeout=None*, *notification=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L938)

Read into a local view, yielding to asyncio until the transfer finishes.

read_batch(*transfers*, ***, *async_op=False*, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L686)

Read each remote buffer or storage view into its local view as one batch.

`transfers` may be a sequence of `(local_view, remote_buffer)` pairs
or a `Batch` returned by `prepare_read_batch()`. See
`write_batch` for backend override requirements.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int) | [Work](../distributed.html#torch.distributed.Work)

*async*read_batch_async(*transfers*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L976)

Read a batch, yielding to asyncio until every transfer finishes.

read_stream(*local_buffer*, *remote_buffer*, ***, *stream=None*, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L842)

Read into a local view in order on `stream` (default: current).

*abstract*register_memory(*tensor*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L554)

Register a contiguous tensor, including after bind/connect or transfers.

Exchange its remote-buffer descriptor with peers before remote access.

Return type:

*Memory*

register_storage(*memory_type*, *location*, *length*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L590)

Register `length` bytes of storage for local reads and writes.

`memory_type` is `"FILE"` with a path or open file descriptor,
`"OBJ"` with an object key, or `"BLOCK"` with a block device id.
`write` stores a registered local view at a `StorageView`'s
byte offset and `read` loads from it. Backends own their file
descriptor reference, so callers may close a passed file descriptor
after registration. Backends reject notifications on storage transfers
with `ValueError`, and check `memory_type` first, raising
`ValueError` for types other than these and `NotImplementedError`
for types the backend or its configuration does not support. Backends
without storage support raise `NotImplementedError` for every input.

Return type:

Storage

send_notification(*peer*, *payload*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L506)

Send a nonempty `payload` to the connected `peer`.

The Work completes once the backend accepted the message, not when the
peer receives it. Raises `ValueError` for an unconnected peer.

Return type:

[*Work*](../distributed.html#torch.distributed.Work)

*abstract static*supported()[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L355)

Return whether the transport can be used in this process.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

unregister_memory(*memory*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L563)

Unregister memory after coordinating with peers to stop remote access.

Wait for locally submitted transfers using this registration first.
Reused registrations share one lifetime: unregistering any handle
invalidates all aliases, existing views, exported descriptors, and
prepared batches referencing it. Register the tensor again and exchange
fresh descriptors before reuse. Repeating unregistration on the same
handle is a no-op while open. Backends without this operation raise
`NotImplementedError`.

unregister_storage(*storage*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L613)

Unregister storage returned by `register_storage`.

Wait for locally submitted transfers using this storage first. Backends
raise `RuntimeError` while transfers using the storage are pending,
including enqueued stream transfers and captured CUDA graphs. The
storage and its views become invalid; later transfers using them on an
open transport raise `RuntimeError`. Repeating unregistration on the
same handle is a no-op while open. Backends without storage support
raise `NotImplementedError`.

wait_notifications(***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L516)

Return received notifications, waiting up to `timeout` for one.

Each notification is returned to exactly one caller. Returns an empty
list on timeout; `timeout=0` returns without waiting. Raises
`RuntimeError` if the transport closes.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[*Notification*]

*async*wait_notifications_async(***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L525)

Like `wait_notifications`, yielding to asyncio while waiting.

Cancellation loses no notifications.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[*Notification*]

*abstract*write(*local_buffer*, *remote_buffer*, ***, *async_op=False*, *timeout=None*, *notification=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L628)

Write a local view; return Work for async_op=True, otherwise zero.

A `notification` is sent to the destination after the write succeeds;
the transfer completes once it has been sent. Storage transfers reject
notifications with `ValueError`.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int) | [*Work*](../distributed.html#torch.distributed.Work)

*async*write_async(*local_buffer*, *remote_buffer*, ***, *timeout=None*, *notification=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L909)

Write a local view, yielding to asyncio until the transfer finishes.

write_batch(*transfers*, ***, *async_op=False*, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L662)

Write each local view to its remote buffer or storage view as one batch.

`transfers` may be a sequence of `(local_view, remote_buffer)` pairs
or a `Batch` returned by `prepare_write_batch()`.
Backends with native batching may override `write_batch`/`read_batch`
directly (for example, to return a single backend-specific `Work`;
overrides receive `Sequence | Batch` and should reject unsupported
`Batch` handles with `TypeError`), or override `_submit_batch`
(and `_submit_prepared_batch` when supporting `Batch`) to reuse
`_BatchWork`. Overrides must validate every pair before starting any,
honor `timeout`, and follow the non-atomic batch contract on
`Transport`.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int) | [Work](../distributed.html#torch.distributed.Work)

*async*write_batch_async(*transfers*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L967)

Write a batch, yielding to asyncio until every transfer finishes.

write_stream(*local_buffer*, *remote_buffer*, ***, *stream=None*, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L819)

Write a local view in order on `stream` (default: current).

Returns once enqueued. Backends with native stream support may override this.

*class*torch.distributed._transport.Memory(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L152)

Memory registered with a transport.

*class*torch.distributed._transport.MemoryView(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L78)

A read-only view of registered memory.

slice(*offset=None*, *length=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L84)

Return a view of a byte range of this one.

`offset` is relative to this view and defaults to 0; `length`
defaults to the rest. Raises `ValueError` unless the range lies within
this view.

Return type:

[*Self*](https://docs.python.org/3/library/typing.html#typing.Self)

*class*torch.distributed._transport.MutableMemoryView(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L103)

A view explicitly permitting writes to its registered memory.

*class*torch.distributed._transport.RemoteBuffer(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L111)

A backend-defined wire descriptor, excluding tensor contents/native handles.

Exchange `serialize()` bytes and reconstruct them with
`Transport.deserialize_remote_buffer()` (or the matching backend
descriptor class's `deserialize()`). Decoders validate their schema and
version without executing code or importing classes named by the payload.
Descriptors grant memory access: exchange them only with authorized peers.

*property*peer_id*: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

The peer that registered this memory, as addressed by notifications.

slice(*offset=None*, *length=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L132)

Return a descriptor for a byte range of this one.

`offset` is relative to this descriptor and defaults to 0; `length`
defaults to the rest. Raises `ValueError` unless the range lies within
this descriptor. The result shares this descriptor's registration and
lifetime, and does not restrict access to the rest of the registration.

Return type:

[*Self*](https://docs.python.org/3/library/typing.html#typing.Self)

*class*torch.distributed._transport.Storage(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L208)

A file, object, or block range registered with a transport.

Views from `to_view` address local byte offsets in the storage and cannot
be serialized or exchanged with peers.

*property*length*: [int](https://docs.python.org/3/builtins/functions.html#int)*

Registered length in bytes.

*property*memory_type*: [Literal](https://docs.python.org/3/library/typing.html#typing.Literal)['FILE', 'OBJ', 'BLOCK']*

`"FILE"`, `"OBJ"`, or `"BLOCK"`.

to_view(*offset=None*, *length=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L226)

Return a local-only view addressing a byte range of this storage.

Return type:

*StorageView*

*class*torch.distributed._transport.StorageView(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L167)

A local-only byte range in storage registered with a transport.

Cannot be serialized or exchanged with peers.

*property*length*: [int](https://docs.python.org/3/builtins/functions.html#int)*

Length of this view in bytes.

*property*memory_type*: [Literal](https://docs.python.org/3/library/typing.html#typing.Literal)['FILE', 'OBJ', 'BLOCK']*

`"FILE"`, `"OBJ"`, or `"BLOCK"`.

*property*offset*: [int](https://docs.python.org/3/builtins/functions.html#int)*

Byte offset of this view from the start of the registered storage.

slice(*offset=None*, *length=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L189)

Return a view of a byte range of this one.

`offset` is relative to this view and defaults to 0; `length`
defaults to the rest. Raises `ValueError` unless the range lies within
this view.

Return type:

[*Self*](https://docs.python.org/3/library/typing.html#typing.Self)

*class*torch.distributed._transport.Batch(**args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_api.py#L245)

Opaque handle for a batch of reads or writes prepared for repeated submission.

Obtain an instance from `Transport.prepare_write_batch()` or
`Transport.prepare_read_batch()` and pass it to
`Transport.write_batch()` / `Transport.write_batch_async()` or
`Transport.read_batch()` / `Transport.read_batch_async()`.
At most one submission may be in flight per batch (after a wait timeout the
batch stays busy until its transfers settle), and a failed transfer
invalidates the batch (prepare a new batch after failure). Prepared
resources are managed by the backend and released automatically when the
batch is garbage collected, when a referenced local registration is
unregistered (after the caller waits for any in-flight submission), or when
the transport closes.

Return type:

Self

*async*torch.distributed._transport.wait_all(*works*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_work.py#L233)

Await Work futures without blocking the asyncio loop.

Timeout and cancellation stop waiting, not transfers. Retain buffers and
wait again (or close the transport) before reusing them. Transfer errors and
iterable errors are reported after draining submitted work, unless this wait
is timed out or cancelled first. Each Work must support `get_future`.
This adapter does not select CUDA streams or establish consumer-stream
ordering; callers must follow their backend's CUDA synchronization contract.

torch.distributed._transport.available_transports()[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_registry.py#L65)

Return registered and discoverable transport names.

Return type:

[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]

torch.distributed._transport.register_transport(*name*, *factory*, ***, *replace=False*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/_registry.py#L20)

Register a transport factory for this process.

## CUDA streams

`read_stream` and `write_stream` order a transfer on `stream`, or the
current CUDA stream if `None`. The transfer starts after prior work on the
stream; later work waits for it to complete. Calls return after enqueueing and
no kernel runs while the transfer is in flight.

```
with torch.cuda.stream(stream):
 source.copy_(producer)
 transport.write_stream(source_view, remote_destination)
 transport.read_stream(destination_view, remote_source)
 consume(destination)
```

Stream transfers can be captured with `torch.cuda.graph`; each replay submits
a new transfer. Register buffers and warm up transfers before capture. Captured
memory buffers stay registered until `close`; replaying after `close` terminates
the process. See storage for captured storage transfers.

```
graph = torch.cuda.CUDAGraph()
with torch.cuda.graph(graph):
 source.copy_(producer)
 transport.write_stream(source_view, remote_destination)
graph.replay()
```

The default implementation awaits `write_async`/`read_async` on a shared
asyncio loop thread and gates the stream with a CUDA stream memory wait. It requires Linux
and GPUDirect RDMA write ordering, and allows 64 outstanding transfers per
stream; captured transfers hold their slot until `close`. Since consumers may
already be enqueued, a failed transfer terminates the process. Backends with
native stream support may override these methods.

## Storage

Backends that support storage move registered tensors to and from files,
objects, or block devices. `register_storage(memory_type, location, length)`
returns a `Storage` whose `to_view()`
returns a local-only `StorageView`
addressing byte offsets in that storage, so the same `read`, `write`,
`read_batch`, `write_batch`, and stream calls work for peers and storage.
`location` is a path (`str` or `os.PathLike`) or open file descriptor for
`"FILE"`, an object key for `"OBJ"`, and a device id for `"BLOCK"`. Backends
own their file descriptor reference, so callers may close a passed file
descriptor after registration.

Storage views cannot be serialized or exchanged with peers, and belong only to
the transport that registered them. Storage transfers raise `ValueError` when
given a notification. Release storage with `unregister_storage` after its
transfers complete; later transfers using its views raise `RuntimeError`. Like
`unregister_memory`, `unregister_storage` raises `RuntimeError` while
transfers, including enqueued `read_stream`/`write_stream` transfers and
captured CUDA graphs, use the storage.

| Backend | Memory types |
| --- | --- |
| NIXL (storage plugin) | `"FILE"`, `"OBJ"`, `"BLOCK"`; see storage plugins |
| Mooncake (`MC_USE_TENT=1` or `MC_USE_TEV1=1`) | `"FILE"` |

Write a tensor to a file and read it back:

```
import os
import torch
from torch.distributed._transport.nixl import NIXLTransport

tensor = torch.randn(1 << 20, device="cuda")
fd = os.open("/mnt/nvme/shard0.bin", os.O_RDWR | os.O_CREAT | os.O_DIRECT)
os.ftruncate(fd, tensor.nbytes)
with NIXLTransport("cuda", plugin="GDS") as transport:
 memory = transport.register_memory(tensor)
 storage = transport.register_storage("FILE", fd, tensor.nbytes)
 os.close(fd)
 file = storage.to_view()
 transport.write(memory.to_view(), file) # tensor -> file offset 0
 transport.read(memory.to_mutable_view(), file) # file offset 0 -> tensor
 transport.unregister_storage(storage)
```

`transport.write_stream(memory.to_view(), file)` instead writes after prior
work on the current CUDA stream.

With Mooncake, set `MC_USE_TENT=1` or `MC_USE_TEV1=1` and use
`MooncakeTransport("cpu")` with a CPU tensor instead; with `O_DIRECT`, align
the tensor. Slices address offsets:
`transport.write(view, file.slice(offset, view.size()))`.

## NIXL backend

The initial backend is NIXL, installed separately with `pip install nixl`.
Its default UCX plugin supports CPU and CUDA memory, subject to the installed
NIXL/UCX build and hardware.

Peers are identified by NIXL agent name. Connecting again with the same
`bind()` bytes is a no-op. While NIXL holds a peer, connecting a restarted peer
under the same agent name raises the backend error. A descriptor whose
well-formed metadata names a different connected peer is rejected without
unloading that peer. Malformed metadata naming a connected peer, even in a
descriptor carrying the sender's own `agent_name`, drops that peer's
descriptors: its pending transfers never complete, `connected()` stays True,
and `close` times out with memory still registered. An endpoint serving
several peers must therefore trust every peer's descriptor metadata; checking
`agent_name` does not prevent this. Peer state grows with each connected peer
and is released only by `close`, which waits for pending transfers to all
peers. The transport does not tie a descriptor to the peer that sent it, so
such an endpoint must also authorize each request, for example by assigning
each client an `agent_name` and checking that the request's
`remote_buffer.agent_name` matches.

`unregister_memory(memory)` deregisters a local allocation without closing the
transport. Wait for local transfers first and coordinate with peers to stop remote
access; the backend cannot detect incoming DMA. All handles sharing a registration,
including previously created views, exported descriptors, their slices, and
prepared batches referencing it, become invalid.
Register again and exchange fresh descriptors before resuming transfers.

Ordinary NIXL transfers return Work objects that retain their request handles
until completion; prepared `Batch` transfers reuse the batch's handles instead
of releasing them on Work completion. `wait_all` and the `*_async` methods
await Work futures. The NIXL adapter resolves those futures by checking native
transfer status. Each live transfer owns a distinct request handle.
Independent requests may overlap; explicitly wait before issuing dependent or
overlapping reads/writes. Completion ordering is not implicit.

NIXL's default wait timeout is 30 seconds. `timeout` is in seconds; `None`
selects the backend default and zero polls without waiting. `Work.wait` instead
takes a `datetime.timedelta`; its zero default selects the transfer's timeout.
Timeout and asyncio cancellation stop waiting, not DMA. The transport retains
pending requests and buffers, even if the caller drops its Work. Wait again or
successfully close before reusing buffers. Coordinate with peers before closing
exposed memory; close only drains locally submitted operations.

`NIXLTransport.close_async` awaits pending transfers before native cleanup.
A timed-out or cancelled close rejects new work and retains resources; retry
close to finish cleanup. Registrations keep the transport alive even after its last outgoing transfer,
because peers may still access exposed memory. Forgotten registrations may retain
resources indefinitely:
call `unregister_memory` or `close` after coordinating with peers.
Checking `is_completed` also releases completed non-prepared requests.
For pending NIXL work, `get_future` requires a running asyncio loop; the loop
must remain running to drive that future. Completed work needs no event loop.

Native metadata, registration, request submission, status checks, and cleanup
calls execute synchronously on the calling thread, except that
`read_batch_async`/`write_batch_async` submit from a worker thread. Their timeouts bound
waiting for that thread, lock acquisition, and transfer completion waits, not execution inside NIXL. Python
cannot interrupt a blocked native call, even when it releases the GIL.

*class*torch.distributed._transport.nixl.NIXLTransport(*device=None*, ***, *plugin='UCX'*, *agent_name=None*, *num_threads=0*, *capture_telemetry=False*, *backend_options=None*, *timeout=30.0*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/nixl/_transport.py#L168)

One-sided tensor transport backed by a NIXL plugin.

Backend options accepted by `new_transport()` include `plugin="UCX"`,
`agent_name=None`, `num_threads=0`, `capture_telemetry=False`,
`backend_options=None`, and `timeout=30.0`.
`backend_options` maps plugin parameter names to strings and is forwarded
to NIXL's `create_backend`. NIXL is an optional dependency, imported only
when selected. Transfers require registered views; raw tensors are rejected
rather than allocated or registered implicitly.

Storage plugins such as `POSIX`, `GDS`, `GDS_MT`, and `OBJ` move
registered tensors to and from files or objects registered with
`register_storage()`.

Notifications use the plugin's NIXL support; NIXL rejects them on plugins
without it, such as storage plugins. Peer ids are agent names. A plugin may
send a transfer's notification only when the initiator checks the transfer,
as UCX does through NIXL 1.5.2 (ai-dynamo/nixl#2439), and NIXL cannot signal
arriving notifications, so a thread polls transfers that carry a
notification, and `wait_notifications` polls for incoming ones with
backoff.

Tensors must be on CPU or the current accelerator; which accelerators work
depends on the NIXL build.

`write_batch` and `read_batch` issue one NIXL request per remote agent
and pair of memory types, and load each remote registration's metadata once
per batch.

*async*close_async(***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/nixl/_transport.py#L1243)

Await outstanding DMA before synchronous native resource cleanup.

Cancellation/timeout retains resources and rejects new submissions.
Retry close after pending work completes. Native cleanup is not
interruptible; peer access must already have been stopped externally.

register_storage(*memory_type*, *location*, *length*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/nixl/_transport.py#L543)

Register storage with the plugin for local reads and writes.

`"FILE"` takes a path, opened read-write until unregistration, or an
open file descriptor, duplicated until unregistration; `"OBJ"` takes
the object key; `"BLOCK"` takes the plugin's block device id. Object
plugins reject writes at nonzero offsets. See
`Transport.register_storage()`.

Return type:

*NIXLStorage*

*class*torch.distributed._transport.nixl.NIXLStorage(*transport*, *registration*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/nixl/_memory.py#L126)

A file, object, or block range registered with a NIXL storage plugin.

to_view(*offset=None*, *length=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/nixl/_memory.py#L143)

Return a local-only view addressing a byte range of this storage.

Return type:

*NIXLStorageView*

*class*torch.distributed._transport.nixl.NIXLStorageView(*storage*, *offset*, *length*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/nixl/_memory.py#L97)

A local-only byte range in NIXL-registered storage.

### Storage plugins

A transport constructed with a NIXL storage plugin supports
`register_storage()` (see
Storage). Plugin availability depends on the NIXL build; check
`nixl_agent.get_plugin_list()`. `GUSLI` requires a `config_file` backend option
and `AZURE_BLOB` requires `AZURE_STORAGE_CONTAINER_NAME` with an account URL or
connection string.

| Plugin | Storage | Tensors | `register_storage` location |
| --- | --- | --- | --- |
| `POSIX` | Local or network files | CPU | `"FILE"`, path or file descriptor |
| `GDS`, `GDS_MT` | Files via GPUDirect Storage (cuFile), including NVMe-oF and parallel file systems | CPU, CUDA | `"FILE"`, `O_DIRECT` file descriptor (paths open without `O_DIRECT`) |
| `OBJ` | S3-compatible objects | CPU | `"OBJ"`, object key |
| `AZURE_BLOB` | Azure Blob Storage | CPU | `"OBJ"`, blob name |
| `GUSLI` | NVMe block devices | CPU | `"BLOCK"`, device id |

Use `plugin="POSIX"` with CPU tensors when GPUDirect Storage is unavailable;
`backend_options={"use_uring": "true"}` selects io_uring. With `O_DIRECT`,
offsets, sizes, and buffers must meet the file system's alignment. Object
plugins write whole objects: writes must start at offset 0, while reads may use
any offset. Credentials follow the AWS SDK defaults unless `access_key` and
`secret_key` are set in `backend_options`.

Store a CPU tensor as an S3 object:

```
tensor = torch.randn(1 << 20)
with NIXLTransport(
 "cpu",
 plugin="OBJ",
 backend_options={
 "bucket": "checkpoints",
 "endpoint_override": "https://s3.example.com", # @lint-ignore
 "region": "us-east-1",
 },
) as transport:
 memory = transport.register_memory(tensor)
 storage = transport.register_storage("OBJ", "step100/shard0", tensor.nbytes)
 transport.write(memory.to_view(), storage.to_view())
```

## Mooncake backend

`MooncakeTransport` uses Mooncake's
Transfer Engine. Peers exchange metadata directly by default
(`metadata_server="P2PHANDSHAKE"`) or through an etcd, Redis, or HTTP metadata
server, where each endpoint publishes a segment named `segment_name`.

With Mooncake's TENT engine (`MC_USE_TENT=1` or `MC_USE_TEV1=1`, set before
constructing the transport), `register_storage("FILE", ...)` registers a local
file. The file must already hold the registered length. TENT may open files
with `O_DIRECT`; file offsets, lengths, and local buffers should then be
aligned to the file system's direct I/O block size. TENT does not support
notifications. Each FILE registration holds file descriptors until the
transport closes, so scope a transport to a bounded set of files.

*class*torch.distributed._transport.mooncake.MooncakeTransport(*device=None*, ***, *host=None*, *protocol='rdma'*, *device_name=''*, *metadata_server='P2PHANDSHAKE'*, *segment_name=None*, *timeout=30.0*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/mooncake/_transport.py#L86)

One-sided tensor transport backed by Mooncake's Transfer Engine.

By default uses Mooncake's P2P metadata exchange: `bind` returns the
endpoint's `host:rpc_port` and `connect` records a peer endpoint without
an external metadata server. With a `metadata_server` such as
`etcd://localhost:2379`, `redis://localhost:6379` or
`http://localhost:8080/metadata`, Mooncake publishes the endpoint's
segment under `segment_name` (default: a unique name) and peers resolve it
there; `bind` returns that name, which is also the peer id. An endpoint
may connect to several peers; reconnecting with the same `bind()` bytes is
a no-op. Peers are addressed by endpoint and their registered segments are
reached directly, so remote descriptors carry no opaque metadata blob.
Mooncake is an optional dependency, imported only when selected. Transfers
require registered views; raw tensors are rejected rather than allocated or
registered implicitly.

There is no per-peer disconnect; `close` releases all peers. A failed
transfer fails only its Work. A timed-out transfer also pins its local
memory, which is never unregistered and rejects further transfers, because
Mooncake may still be accessing it. The transfer's storage also rejects
further transfers; unregistering it succeeds, but Mooncake may still write
the file afterwards, even if the same path is registered again. Descriptors
are not tied to the peer that sent them, so an endpoint serving several
peers must authorize each request, for example by checking
`remote_buffer.endpoint`.

Mooncake has no completion callback or fd yet, so transfers are submitted
with `batch_transfer_async` and a single poller thread per transport checks
them with `transfer_check_status`, backing off while nothing completes and
sleeping while nothing is in flight. The poller settles each Work, which
wakes `write_async`/`read_async`/`close_async` through the asyncio
future bridge without blocking the loop. The short lock-guarded
submit/cleanup sections are offloaded with `asyncio.to_thread` rather than
spinning on the lock.

Notifications are sent by zero-length transfers carrying a Mooncake notify,
on a small thread pool, since Mooncake's Python API has no standalone
notify. A transfer's notification is sent the same way after the transfer
succeeds: in Mooncake 0.3.14 a notify attached to a nonempty RDMA transfer
can be lost. Mooncake cannot signal arriving notifies either, so
`wait_notifications` polls for them with backoff. Peer ids are `bind`
endpoints. Mooncake keeps at most 1024 undrained notifies
on some paths, silently dropping the oldest after the sender saw success,
so receivers must drain them regularly. Notifications are unsupported with
Mooncake's TENT engine (`MC_USE_TENT=1` or `MC_USE_TEV1=1`).

With a metadata server, Mooncake picks the address it publishes (see
`MC_TCP_BIND_ADDRESS` and `MOONCAKE_LOCAL_HOSTNAME`) and `host` is
unused.

With TENT, `register_storage()` registers local files. TENT may open
them with `O_DIRECT`; file offsets, lengths and local buffers should then
be aligned to the file system's direct I/O block size.

register_storage(*memory_type*, *location*, *length*, ***, *timeout=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/mooncake/_transport.py#L423)

Register the first `length` bytes of a local file.

Only `"FILE"` is supported, with a path or a read-write file
descriptor for a regular file this process can reopen read-write (TENT
reopens the path), and requires the TENT engine (`MC_USE_TENT=1` or
`MC_USE_TEV1=1`, set before constructing the transport).
The file must hold at least `length` bytes. The transport holds its
own file descriptors until it is closed, including after unregistering.
See `Transport.register_storage()`.

Return type:

*MooncakeStorage*

*class*torch.distributed._transport.mooncake.MooncakeStorage(*transport*, *registration*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/mooncake/_memory.py#L114)

A file range registered with a Mooncake transport.

to_view(*offset=None*, *length=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/mooncake/_memory.py#L131)

Return a local-only view addressing a byte range of this storage.

Return type:

*MooncakeStorageView*

*class*torch.distributed._transport.mooncake.MooncakeStorageView(*storage*, *offset*, *length*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/distributed/_transport/mooncake/_memory.py#L85)

A local-only byte range in a Mooncake-registered file.