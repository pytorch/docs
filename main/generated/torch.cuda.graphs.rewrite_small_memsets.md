# torch.cuda.graphs.rewrite_small_memsets

torch.cuda.graphs.rewrite_small_memsets(***, *max_bytes=8192*)[[source]](https://github.com/pytorch/pytorch/blob/79f8393d62864712919865e5fe9656411f57b0f2/torch/cuda/graphs.py#L409)

Return a capture-end hook that replaces the memset nodes of at most
`max_bytes` bytes in the captured graph (what `zero_()` on a small dense tensor
records) with fill-kernel nodes, keeping their dependencies, edge data and
`mark_kernels` annotations. The memory a replay writes is unchanged. What graph
inspection reports is not: node types, counts and handles from
[`CUDAGraph.raw_cuda_graph()`](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph.raw_cuda_graph), the output of `get_graph_data` and
`export_dot()`, and profiler traces, where those `Memset` events become fill
kernels.

Nothing registers this hook by default. Register it on the graphs that should be
rewritten with [`CUDAGraph.register_capture_end_hook()`](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph.register_capture_end_hook), or for every graph of
the process with [`register_graph_capture_end_hook()`](torch.cuda.graphs.register_graph_capture_end_hook.html#torch.cuda.graphs.register_graph_capture_end_hook):

```
g = torch.cuda.CUDAGraph()
g.register_capture_end_hook(torch.cuda.graphs.rewrite_small_memsets())
```

Whether it helps depends on the graph: a small memset node replays slower than a
kernel node and interrupts the launch pipelining of the kernels around it, but
whether the replacement kernel is scheduled together with its neighbours depends on
conditions that are not a stable interface. Measure replay time before enabling it.

Only what `cudaMemsetAsync` records (1-D, byte-sized elements) is rewritten; nodes
inside child or conditional graphs are left alone. A node that cannot be rewritten
raises: with a per-graph registration the error propagates out of the capture, while
global hooks have their errors swallowed like those of any other global hook. In
particular, a graph that contains memory allocation or free nodes does not allow
nodes to be destroyed, so the hook raises on it.

Annotations are carried over only when the hook runs at the end of a capture made
with `torch.cuda.graph(..., enable_annotations=True)`. Two cases are neither
detected nor supported: a memset captured on a green-context stream, and a memset
whose destination belongs to another device than the stream it was captured on.

Requires the cuda-bindings package (13.2 or newer) and a CUDA 13.2 or newer driver;
raises [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) otherwise.

Warning

This API is in beta and may change in future releases.

Return type:

[*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[*CUDAGraph*](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph)], None]