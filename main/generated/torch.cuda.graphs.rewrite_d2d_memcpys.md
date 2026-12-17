# torch.cuda.graphs.rewrite_d2d_memcpys

torch.cuda.graphs.rewrite_d2d_memcpys()[[source]](https://github.com/pytorch/pytorch/blob/de54147e8d585ae4345cb85a785d57d1a26f8380/torch/cuda/graphs.py#L654)

Return a capture-end hook that replaces intra-device 1-D device-to-device
memcpy nodes in the captured graph with single-kernel copy nodes, keeping their
dependencies, edge data and `mark_kernels` annotations.

CUDA graph instantiation normally lowers each intra-device D2D memcpy node to two
executable compute-kernel nodes (marking the second inactive when unused, which
still adds launch overhead and breaks 1-to-1 CUPTI attribution). Replacing local
D2D memcpy nodes with a single copy kernel avoids the 2-node expansion while
leaving host transfers, peer-to-peer transfers (including cross-host MNNVL peer
GPU-0 imports), multicast mappings, overlapping ranges, and 2-D/3-D copies on the
original memcpy nodes.

Nothing registers this hook by default. Register it on the graphs that should be
rewritten with [`CUDAGraph.register_capture_end_hook()`](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph.register_capture_end_hook), or for every graph of
the process with [`register_graph_capture_end_hook()`](torch.cuda.graphs.register_graph_capture_end_hook.html#torch.cuda.graphs.register_graph_capture_end_hook):

```
g = torch.cuda.CUDAGraph()
g.register_capture_end_hook(torch.cuda.graphs.rewrite_d2d_memcpys())
```

Nodes inside child or conditional graphs are left alone. Ineligible copies (host,
peer-to-peer, multicast, overlapping, or 2-D/3-D) are left on the original memcpy
nodes; an eligible node that cannot be rewritten raises (for example, a graph
holding memory allocation or free nodes forbids node destruction). Annotations are
carried over when captured with `enable_annotations=True`. Memcpy nodes captured
on a green-context stream are neither detected nor supported.

Requires Linux with DMA-BUF support (`CU_DEVICE_ATTRIBUTE_DMA_BUF_SUPPORTED`),
the cuda-bindings package (13.2 or newer), and a CUDA 13.2 or newer driver; raises
[`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError) otherwise.

Warning

This API is in beta and may change in future releases.

Return type:

[*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[*CUDAGraph*](torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph)], None]