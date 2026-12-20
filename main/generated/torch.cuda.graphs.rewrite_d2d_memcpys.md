# torch.cuda.graphs.rewrite_d2d_memcpys

torch.cuda.graphs.rewrite_d2d_memcpys()[[source]](https://github.com/pytorch/pytorch/blob/1069c6a803ceca957febd4008595fb3cd44ce6c3/torch/cuda/graphs.py#L925)

Return a capture-end hook that replaces intra-device 1-D device-to-device
memcpy nodes in the captured graph with single-kernel copy nodes, keeping their
dependencies, edge data and `mark_kernels` annotations.

CUDA graph instantiation normally lowers each intra-device D2D memcpy node (and
each `flags == 0` local D2D entry of a `CU_GRAPH_NODE_TYPE_MEMCPY_BATCH` node
from `cudaMemcpyWithAttributesAsync` / `cudaMemcpyBatchAsync`) to two
executable compute-kernel nodes (marking the second inactive when unused, which
still adds launch overhead and breaks 1-to-1 CUPTI attribution). Replacing local
D2D copies with a single copy kernel avoids the 2-node expansion while leaving
host transfers, peer-to-peer transfers (including cross-host MNNVL peer GPU-0
imports), multicast mappings, `PreferOverlapWithCompute` copies (`flags != 0`),
overlapping ranges, and 2-D/3-D copies on the original memcpy nodes. A multi-entry
`MEMCPY_BATCH` node is replaced by a per-entry chain of copy kernels (linked with
`CU_GRAPH_KERNEL_NODE_PORT_LAUNCH_ORDER` on `sm_90+`). When a `MEMCPY_BATCH`
node mixes eligible local `flags == 0` entries with ineligible ones, the eligible
entries are split out as a kernel chain in parallel with the batch node, which is
shrunk in place to retain the rest.

Nothing registers this hook by default. Register it on the graphs that should be
rewritten with [`CUDAGraph.register_capture_end_hook()`](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph.register_capture_end_hook), or for every graph of
the process with [`register_graph_capture_end_hook()`](torch.cuda.graphs.register_graph_capture_end_hook.html#torch.cuda.graphs.register_graph_capture_end_hook):

```
g = torch.cuda.CUDAGraph()
g.register_capture_end_hook(torch.cuda.graphs.rewrite_d2d_memcpys())
```

Nodes inside child or conditional graphs are left alone. Eligibility is determined
from pointer attributes (not `cudaMemcpyKind`). Graphs containing both memcpy
(or `MEMCPY_BATCH`) nodes and memory allocation or free nodes raise
[`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) before mutating the graph; other driver errors during node
replacement roll back the current node and raise [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError). Annotations
are carried over when captured with `enable_annotations=True`. Memcpy nodes
captured on a green-context stream are neither detected nor supported.

Requires Linux with DMA-BUF support (`CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED`),
the cuda-bindings package (13.2 or newer; 13.5 or newer to rewrite
`MEMCPY_BATCH` nodes), and a CUDA 13.2 or newer driver (13.5 or newer for
`MEMCPY_BATCH`); raises [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) otherwise.

Warning

This API is in beta and may change in future releases.

Return type:

[*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[*CUDAGraph*](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph)], None]