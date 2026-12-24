# torch.cuda

This package adds support for CUDA tensor types.

It implements the same function as CPU tensors, but they utilize
GPUs for computation.

It is lazily initialized, so you can always import it, and use
[`is_available()`](generated/torch.cuda.is_available.html#torch.cuda.is_available) to determine if your system supports CUDA.

[CUDA semantics](notes/cuda.html#cuda-semantics) has more details about working with CUDA.

| [`StreamContext`](generated/torch.cuda.StreamContext.html#torch.cuda.StreamContext) | Context-manager that selects a given stream. |
| --- | --- |
| [`can_device_access_peer`](generated/torch.cuda.can_device_access_peer.html#torch.cuda.can_device_access_peer) | Check if peer access between two devices is possible. |
| [`check_error`](generated/torch.cuda.check_error.html#torch.cuda.check_error) | Raise an error if the result of a CUDA runtime API call is not success. |
| [`current_blas_handle`](generated/torch.cuda.current_blas_handle.html#torch.cuda.current_blas_handle) | Return the `cublasHandle_t` pointer for the current device and stream. |
| [`current_solver_handle`](generated/torch.cuda.current_solver_handle.html#torch.cuda.current_solver_handle) | Return cusolverDnHandle_t pointer to current cuSOLVER handle |
| [`current_device`](generated/torch.cuda.current_device.html#torch.cuda.current_device) | Return the index of a currently selected device. |
| [`current_stream`](generated/torch.cuda.current_stream.html#torch.cuda.current_stream) | Return the currently selected [`Stream`](generated/torch.cuda.Stream_class.html#torch.cuda.Stream) for a given device. |
| [`cudart`](generated/torch.cuda.cudart.html#torch.cuda.cudart) | Retrieves the CUDA runtime API module. |
| [`default_stream`](generated/torch.cuda.default_stream.html#torch.cuda.default_stream) | Return the default [`Stream`](generated/torch.cuda.Stream_class.html#torch.cuda.Stream) for a given device. |
| [`device`](generated/torch.cuda.device.html#torch.cuda.device) | Context-manager that changes the selected device. |
| [`device_count`](generated/torch.cuda.device_count.html#torch.cuda.device_count) | Return the number of GPUs available. |
| [`device_memory_used`](generated/torch.cuda.device_memory_used.html#torch.cuda.device_memory_used) | Return used global (device) memory in bytes as given by nvidia-smi or amd-smi. |
| [`device_of`](generated/torch.cuda.device_of.html#torch.cuda.device_of) | Context-manager that changes the current device to that of given object. |
| [`get_arch_list`](generated/torch.cuda.get_arch_list.html#torch.cuda.get_arch_list) | Return list CUDA architectures this library was compiled for. |
| [`get_device_capability`](generated/torch.cuda.get_device_capability.html#torch.cuda.get_device_capability) | Get the cuda capability of a device. |
| [`get_device_name`](generated/torch.cuda.get_device_name.html#torch.cuda.get_device_name) | Get the name of a device. |
| [`get_device_properties`](generated/torch.cuda.get_device_properties.html#torch.cuda.get_device_properties) | Get the properties of a device. |
| [`get_gencode_flags`](generated/torch.cuda.get_gencode_flags.html#torch.cuda.get_gencode_flags) | Return NVCC gencode flags this library was compiled with. |
| [`get_stream_from_external`](generated/torch.cuda.get_stream_from_external.html#torch.cuda.get_stream_from_external) | Return a [`Stream`](generated/torch.cuda.Stream_class.html#torch.cuda.Stream) from an externally allocated CUDA stream. |
| [`get_sync_debug_mode`](generated/torch.cuda.get_sync_debug_mode.html#torch.cuda.get_sync_debug_mode) | Return current value of debug mode for cuda synchronizing operations. |
| [`init`](generated/torch.cuda.init.html#torch.cuda.init) | Initialize PyTorch's CUDA state. |
| [`ipc_collect`](generated/torch.cuda.ipc_collect.html#torch.cuda.ipc_collect) | Force collects GPU memory after it has been released by CUDA IPC. |
| [`is_available`](generated/torch.cuda.is_available.html#torch.cuda.is_available) | Return a bool indicating if CUDA is currently available. |
| [`is_bf16_supported`](generated/torch.cuda.is_bf16_supported.html#torch.cuda.is_bf16_supported) | Return a bool indicating if the current CUDA/ROCm device supports dtype bfloat16. |
| [`is_initialized`](generated/torch.cuda.is_initialized.html#torch.cuda.is_initialized) | Return whether PyTorch's CUDA state has been initialized. |
| [`is_tf32_supported`](generated/torch.cuda.is_tf32_supported.html#torch.cuda.is_tf32_supported) | Return a bool indicating if the current CUDA/ROCm device supports dtype tf32. |
| [`memory_usage`](generated/torch.cuda.memory_usage.html#torch.cuda.memory_usage) | Return the percent of time over the past sample period during which global (device) memory was being read or written as given by nvidia-smi. |
| [`set_device`](generated/torch.cuda.set_device.html#torch.cuda.set_device) | Set the current device. |
| [`set_stream`](generated/torch.cuda.set_stream.html#torch.cuda.set_stream) | Set the current stream. This is a wrapper API to set the stream. |
| [`set_sync_debug_mode`](generated/torch.cuda.set_sync_debug_mode.html#torch.cuda.set_sync_debug_mode) | Set the debug mode for cuda synchronizing operations. |
| [`stream`](generated/torch.cuda.stream_function.html#torch.cuda.stream) | Wrap around the Context-manager StreamContext that selects a given stream. |
| [`synchronize`](generated/torch.cuda.synchronize.html#torch.cuda.synchronize) | Wait for all kernels in all streams on a CUDA device to complete. |
| [`utilization`](generated/torch.cuda.utilization.html#torch.cuda.utilization) | Return the percent of time over the past sample period during which one or more kernels was executing on the GPU as given by nvidia-smi. |
| [`temperature`](generated/torch.cuda.temperature.html#torch.cuda.temperature) | Return the average temperature of the GPU sensor in Degrees C (Centigrades). |
| [`power_draw`](generated/torch.cuda.power_draw.html#torch.cuda.power_draw) | Return the average power draw of the GPU sensor in mW (MilliWatts) |
| [`clock_rate`](generated/torch.cuda.clock_rate.html#torch.cuda.clock_rate) | Return the clock speed of the GPU SM in MHz (megahertz) over the past sample period as given by nvidia-smi. |
| [`AcceleratorError`](generated/torch.cuda.AcceleratorError.html#torch.cuda.AcceleratorError) | Exception raised while executing on device |
| [`OutOfMemoryError`](generated/torch.cuda.OutOfMemoryError.html#torch.cuda.OutOfMemoryError) | Exception raised when device is out of memory |

## Random Number Generator

| [`get_rng_state`](generated/torch.cuda.get_rng_state.html#torch.cuda.get_rng_state) | Return the random number generator state of the specified GPU as a ByteTensor. |
| --- | --- |
| [`get_rng_state_all`](generated/torch.cuda.get_rng_state_all.html#torch.cuda.get_rng_state_all) | Return a list of ByteTensor representing the random number states of all devices. |
| [`set_rng_state`](generated/torch.cuda.set_rng_state.html#torch.cuda.set_rng_state) | Set the random number generator state of the specified GPU. |
| [`set_rng_state_all`](generated/torch.cuda.set_rng_state_all.html#torch.cuda.set_rng_state_all) | Set the random number generator state of all devices. |
| [`manual_seed`](generated/torch.cuda.manual_seed.html#torch.cuda.manual_seed) | Set the seed for generating random numbers for the current GPU. |
| [`manual_seed_all`](generated/torch.cuda.manual_seed_all.html#torch.cuda.manual_seed_all) | Set the seed for generating random numbers on all GPUs. |
| [`seed`](generated/torch.cuda.seed.html#torch.cuda.seed) | Set the seed for generating random numbers to a random number for the current GPU. |
| [`seed_all`](generated/torch.cuda.seed_all.html#torch.cuda.seed_all) | Set the seed for generating random numbers to a random number on all GPUs. |
| [`initial_seed`](generated/torch.cuda.initial_seed.html#torch.cuda.initial_seed) | Return the current random seed of the current GPU. |

## Communication collectives

| [`comm.broadcast`](generated/torch.cuda.comm.broadcast.html#torch.cuda.comm.broadcast) | Broadcasts a tensor to specified GPU devices. |
| --- | --- |
| [`comm.broadcast_coalesced`](generated/torch.cuda.comm.broadcast_coalesced.html#torch.cuda.comm.broadcast_coalesced) | Broadcast a sequence of tensors to the specified GPUs. |
| [`comm.reduce_add`](generated/torch.cuda.comm.reduce_add.html#torch.cuda.comm.reduce_add) | Sum tensors from multiple GPUs. |
| [`comm.reduce_add_coalesced`](generated/torch.cuda.comm.reduce_add_coalesced.html#torch.cuda.comm.reduce_add_coalesced) | Sum tensors from multiple GPUs. |
| [`comm.scatter`](generated/torch.cuda.comm.scatter.html#torch.cuda.comm.scatter) | Scatters tensor across multiple GPUs. |
| [`comm.gather`](generated/torch.cuda.comm.gather.html#torch.cuda.comm.gather) | Gathers tensors from multiple GPU devices. |

## Streams and events

| [`Stream`](generated/torch.cuda.Stream_class.html#torch.cuda.Stream) | Wrapper around a CUDA stream. |
| --- | --- |
| [`ExternalStream`](generated/torch.cuda.ExternalStream.html#torch.cuda.ExternalStream) | Wrapper around an externally allocated CUDA stream. |
| [`Event`](generated/torch.cuda.Event.html#torch.cuda.Event) | Wrapper around a CUDA event. |
| [`execute_on_streams`](generated/torch.cuda.execute_on_streams.html#torch.cuda.execute_on_streams) | Enqueue a callback on each stream and join its work to the caller stream. |

### Fork/join execution

`torch.cuda.execute_on_streams(streams, fn, *inputs)` calls `fn` with corresponding
items from each input sequence on each supplied stream, and returns a list of
results in stream order. Each input sequence must have one item per stream.
Ordinary streams, green-context streams, and mixtures are supported.
Callbacks run sequentially on the host, but their CUDA work can run concurrently.
Each stream waits for work already queued on the caller's current stream;
subsequent caller-stream work waits for all work queued by the callbacks.
This also applies to a single stream and to work queued before a callback raises.

On the caller's device, the helper switches directly between streams and restores
the caller once. Cross-device execution uses `torch.cuda.stream` to restore
per-device stream state. Neither path synchronizes the host. After an exception,
remaining callbacks are not invoked. Callbacks must enqueue work on the supplied
stream or explicitly join other streams they use. The caller stream is the
fork/join point, not every device's current stream.

Keep tensors and any owning green contexts alive until their work completes;
the usual cross-stream tensor lifetime rules still apply.
Callbacks can enter `torch.cuda.use_mem_pool` themselves to choose the allocator
used for their results.

## Graphs (beta)

| [`is_current_stream_capturing`](generated/torch.cuda.is_current_stream_capturing.html#torch.cuda.is_current_stream_capturing) | Return True if CUDA graph capture is underway on the current CUDA stream, False otherwise. |
| --- | --- |
| [`graph_pool_handle`](generated/torch.cuda.graph_pool_handle.html#torch.cuda.graph_pool_handle) | Return an opaque token representing the id of a graph memory pool. |
| [`CUDAGraph`](generated/torch.cuda.CUDAGraph.html#torch.cuda.CUDAGraph) | Wrapper around a CUDA graph. |
| [`graph`](generated/torch.cuda.graph.html#torch.cuda.graph) | Context-manager that captures CUDA work into a [`torch.cuda.CUDAGraph`](generated/torch.cuda.CUDAGraph.html#torch.cuda.CUDAGraph) object for later replay. |
| [`make_graphed_callables`](generated/torch.cuda.make_graphed_callables.html#torch.cuda.make_graphed_callables) | Accept callables (functions or [`nn.Module`](generated/torch.nn.Module.html#torch.nn.Module)s) and returns graphed versions. |
| [`export_dot`](generated/torch.cuda.export_dot.html#torch.cuda.export_dot) | Return a capture-end hook that dumps the captured graph to `path` in Graphviz DOT format. |
| [`export_graph_data`](generated/torch.cuda.export_graph_data.html#torch.cuda.export_graph_data) | Return a post-instantiate hook that pickles [`CUDAGraph.get_graph_data()`](generated/torch.cuda.CUDAGraph.html#torch.cuda.CUDAGraph.get_graph_data) to `path`. |

### CUDA graph lifecycle hooks

Register callbacks that fire at each point in any CUDA graph's lifecycle - capture
start, capture end, instantiate, each replay, and destroy - for example, a profiler
observing graph lifecycle without the graph code carrying any consumer knowledge, and
including graphs the consumer did not build. Registering a hook is the opt-in and the whole
API - the graph fires them; with none registered they are no-ops. Each has a per-graph
counterpart on [`torch.cuda.CUDAGraph`](generated/torch.cuda.CUDAGraph.html#torch.cuda.CUDAGraph). Live in `torch.cuda.graphs`.

[`torch.cuda.graphs.rewrite_small_memsets()`](generated/torch.cuda.graphs.rewrite_small_memsets.html#torch.cuda.graphs.rewrite_small_memsets) returns a ready-made capture-end hook. It
replaces small memset nodes - what `zero_()` on a small dense tensor records - with
fill-kernel nodes, which can replay faster inside a graph of kernels.
[`torch.cuda.graphs.rewrite_d2d_memcpys()`](generated/torch.cuda.graphs.rewrite_d2d_memcpys.html#torch.cuda.graphs.rewrite_d2d_memcpys) replaces intra-device 1-D device-to-device
memcpy nodes (and, with `cuda-bindings >= 13.5` on CUDA 13.5+ drivers, `flags == 0`
local copies inside `MEMCPY_BATCH` nodes from `cudaMemcpyWithAttributesAsync` /
`cudaMemcpyBatchAsync` as a per-entry chain of copy kernels) with single-kernel copy
nodes, avoiding CUDA's 2-exec-node lowering while keeping host, peer-to-peer, multicast,
and `PreferOverlapWithCompute` copies on copy engines. Both are opt-in: register
them on the graphs, or globally in the application, that were measured to benefit.

| [`register_graph_capture_start_hook`](generated/torch.cuda.graphs.register_graph_capture_start_hook.html#torch.cuda.graphs.register_graph_capture_start_hook) | Register a hook run with each CUDA graph as its capture begins. |
| --- | --- |
| [`register_graph_capture_end_hook`](generated/torch.cuda.graphs.register_graph_capture_end_hook.html#torch.cuda.graphs.register_graph_capture_end_hook) | Register a hook run with each CUDA graph when its capture ends, while the captured `cudaGraph_t` is still live (see [`CUDAGraph.register_capture_end_hook()`](generated/torch.cuda.graphs.CUDAGraph.html#torch.cuda.graphs.CUDAGraph.register_capture_end_hook)). |
| [`register_graph_instantiate_hook`](generated/torch.cuda.graphs.register_graph_instantiate_hook.html#torch.cuda.graphs.register_graph_instantiate_hook) | Register a hook run with each CUDA graph right after it is instantiated. |
| [`register_graph_replay_start_hook`](generated/torch.cuda.graphs.register_graph_replay_start_hook.html#torch.cuda.graphs.register_graph_replay_start_hook) | Register a hook run with each CUDA graph at the start of every replay, just before it is launched. |
| [`register_graph_replay_end_hook`](generated/torch.cuda.graphs.register_graph_replay_end_hook.html#torch.cuda.graphs.register_graph_replay_end_hook) | Register a hook run with each CUDA graph at the end of every replay, once the replay is *enqueued* (the launch is asynchronous, so the GPU work has not completed). |
| [`register_graph_destroy_hook`](generated/torch.cuda.graphs.register_graph_destroy_hook.html#torch.cuda.graphs.register_graph_destroy_hook) | Register `fn(graph_ids)` to run when a CUDA graph is destroyed. |
| [`rewrite_small_memsets`](generated/torch.cuda.graphs.rewrite_small_memsets.html#torch.cuda.graphs.rewrite_small_memsets) | Return a capture-end hook that replaces the memset nodes of at most `max_bytes` bytes in the captured graph (what `zero_()` on a small dense tensor records) with fill-kernel nodes, keeping their dependencies, edge data and `mark_kernels` annotations. |
| [`rewrite_d2d_memcpys`](generated/torch.cuda.graphs.rewrite_d2d_memcpys.html#torch.cuda.graphs.rewrite_d2d_memcpys) | Return a capture-end hook that replaces intra-device 1-D device-to-device memcpy nodes in the captured graph with single-kernel copy nodes, keeping their dependencies, edge data and `mark_kernels` annotations. |

## Graph Kernel Annotations (prototype)

`torch.cuda.graph_annotations` annotates the kernels captured in a CUDA
graph with user metadata, keyed so the annotations can be joined against
the `graph node id` field on kernel events in profiler traces. Enable
recording per capture with the `enable_annotations` argument of
[`torch.cuda.graph`](generated/torch.cuda.graph.html#torch.cuda.graph), then wrap regions of the captured workload in
[`mark_kernels()`](generated/torch.cuda.graph_annotations.mark_kernels.html#torch.cuda.graph_annotations.mark_kernels) scopes.

These APIs require the `cuda-bindings` package and a CUDA driver that
supports `cudaGraphNodeGetToolsId` (CUDA 13.1 or newer, or an equivalent
cuda-compat package); recording silently degrades to a no-op otherwise, and
is not supported on ROCm. Use
[`is_available()`](generated/torch.cuda.graph_annotations.is_available.html#torch.cuda.graph_annotations.is_available) to check support.

The end-to-end workflow: annotate during capture, profile the replay,
then merge the annotations into the exported trace and view it in
[Perfetto](https://ui.perfetto.dev).

Note

Keep the graphs alive until all profiles using their annotations have been
exported. For asynchronous Cuspy exports, also call
`prof.wait_for_exports()` before resetting or destroying the graphs.
Stopping the profiler or synchronizing CUDA alone does not guarantee that
buffered profiling records have been processed. Resetting or destroying a
graph removes its annotations, so pending profiles can lose that metadata.
Save any Python launch stacks before graph cleanup as well.

During capture:

```
import torch
from torch.cuda.graph_annotations import mark_kernels, get_kernel_annotations

x = torch.randn(1024, 1024, device="cuda")

# Warmup: run the workload once outside capture so lazy initialization
# (e.g. cuBLAS handles) does not end up in -- or invalidate -- the capture.
y = x @ x.t()
z = torch.relu(y) @ x
torch.cuda.synchronize()

g = torch.cuda.CUDAGraph()
with torch.cuda.graph(g, enable_annotations=True):
 with mark_kernels("attention"):
 y = x @ x.t()
 with mark_kernels({"name": "mlp", "layer": 3}):
 z = torch.relu(y) @ x

with torch.profiler.profile() as prof:
 g.replay()
 torch.cuda.synchronize()
prof.export_chrome_trace("trace.json")
```

Each kernel event in the exported trace carries a `graph node id` in its
`args`; the recorded annotations are keyed by the same ids, so merging
them into the trace is a dictionary lookup:

```
import json

annotations = get_kernel_annotations()
with open("trace.json") as f:
 trace = json.load(f)
for event in trace["traceEvents"]:
 node_id = event.get("args", {}).get("graph node id")
 for ann in annotations.get(node_id, []):
 event["args"].update(ann)
with open("trace_annotated.json", "w") as f:
 json.dump(trace, f)
```

Opening `trace_annotated.json` in [Perfetto](https://ui.perfetto.dev)
(or `chrome://tracing`) and clicking a kernel from the graph replay now
shows the annotation fields - `name: attention` or `name: mlp`,
`layer: 3` - alongside the kernel's grid and block sizes, identifying
which region of the captured workload each kernel came from.

Because annotations live in a process-global registry keyed by ids that
match the profiler's, the pickle of `dict(get_kernel_annotations())`
can equally be saved next to a trace and joined offline.

To capture Python launch stacks as well, set
`annotation_config={"record_py_stacks": True}` with `enable_annotations=True`.
Recording uses Cuspy's CUPTI node-creation callbacks, even when no profiler
session is running. It requires `cupti-python`, a CUDA >= 13.5 build, CUPTI >= 13.5,
and a CUPTI subscription not already held by Kineto, Nsight Systems, or another profiler.
Use Cuspy for subsequent GPU profiling in the same process. Disable autograd
multithreading during both warmup and capture.

Stacks contain user Python frames on the launching thread for kernel, memcpy,
memset, batch-memory, event, and host nodes. Framework and generated Inductor
frames are omitted by default; C++ autograd nodes do not recover their forward Python
stacks. Conditional and child-graph body stacks require `key_by="source"`
(CUPTI and driver >= 13.4); they are omitted with `key_by="exec"`.

```
from torch.cuda.graph_annotations import dump_kernel_py_stacks

g = torch.cuda.CUDAGraph()
with (
 torch.autograd.grad_mode.set_multithreading_enabled(False),
 torch.cuda.graph(
 g, enable_annotations=True, annotation_config={"record_py_stacks": True}
 ),
):
 y = x @ x.t()
dump_kernel_py_stacks("graph_stacks.json.gz")
```

Use `annotation_config["py_stack_filter_paths"]` to customize filtering:
`None` keeps the defaults, a list or tuple of directory paths replaces them,
and `[]` disables frame filtering. For example, `{"record_py_stacks": True, "py_stack_filter_paths": ["/my_project/wrappers"]}` excludes only frames in that directory. Paths match
on directory boundaries, and relative paths are resolved when capture begins.

Read stacks with [`get_kernel_py_stacks()`](generated/torch.cuda.graph_annotations.get_kernel_py_stacks.html#torch.cuda.graph_annotations.get_kernel_py_stacks)
or save them beside the trace with
[`dump_kernel_py_stacks()`](generated/torch.cuda.graph_annotations.dump_kernel_py_stacks.html#torch.cuda.graph_annotations.dump_kernel_py_stacks). The gzip-compressed
JSON maps decimal node-id strings to newline-separated `filename:line:function`
frames, innermost first. With the default `key_by="exec"`, look up a Cuspy
Chrome trace event using `str((args["graph id"] << 32) | args["graph node id"])`.
For consumers reading CUPTI's `sourceGraphNodeId`, use `key_by="source"`
and look up that ID directly.
Save after instantiation and before resetting or destroying the graph.

| [`is_available`](generated/torch.cuda.graph_annotations.is_available.html#torch.cuda.graph_annotations.is_available) | Return whether CUDA graph annotation recording is supported. |
| --- | --- |
| [`mark_kernels`](generated/torch.cuda.graph_annotations.mark_kernels.html#torch.cuda.graph_annotations.mark_kernels) | Context manager that annotates GPU work captured within its scope. |
| [`get_kernel_annotations`](generated/torch.cuda.graph_annotations.get_kernel_annotations.html#torch.cuda.graph_annotations.get_kernel_annotations) | Return the live registry of recorded kernel annotations. |
| [`get_kernel_py_stacks`](generated/torch.cuda.graph_annotations.get_kernel_py_stacks.html#torch.cuda.graph_annotations.get_kernel_py_stacks) | Return Python launch stacks recorded during CUDA graph capture. |
| [`dump_kernel_py_stacks`](generated/torch.cuda.graph_annotations.dump_kernel_py_stacks.html#torch.cuda.graph_annotations.dump_kernel_py_stacks) | Save recorded CUDA graph launch stacks as gzip-compressed JSON. |
| [`clear_kernel_annotations`](generated/torch.cuda.graph_annotations.clear_kernel_annotations.html#torch.cuda.graph_annotations.clear_kernel_annotations) | Clear all recorded kernel annotations. |

This package adds support for device memory management implemented in CUDA.

## Memory management

| [`empty_cache`](generated/torch.cuda.memory.empty_cache.html#torch.cuda.memory.empty_cache) | Release all unoccupied cached memory currently held by the caching allocator so that those can be used in other GPU application and visible in nvidia-smi. |
| --- | --- |
| [`get_per_process_memory_fraction`](generated/torch.cuda.memory.get_per_process_memory_fraction.html#torch.cuda.memory.get_per_process_memory_fraction) | Get memory fraction for a process. |
| [`list_gpu_processes`](generated/torch.cuda.memory.list_gpu_processes.html#torch.cuda.memory.list_gpu_processes) | Return a human-readable printout of the running processes and their GPU memory use for a given device. |
| [`mem_get_info`](generated/torch.cuda.memory.mem_get_info.html#torch.cuda.memory.mem_get_info) | Return the global free and total GPU memory for a given device using cudaMemGetInfo. |
| [`memory_stats`](generated/torch.cuda.memory.memory_stats.html#torch.cuda.memory.memory_stats) | Return a dictionary of CUDA memory allocator statistics for a given device. |
| [`memory_stats_as_nested_dict`](generated/torch.cuda.memory.memory_stats_as_nested_dict.html#torch.cuda.memory.memory_stats_as_nested_dict) | Return the result of `memory_stats()` as a nested dictionary. |
| [`reset_accumulated_memory_stats`](generated/torch.cuda.memory.reset_accumulated_memory_stats.html#torch.cuda.memory.reset_accumulated_memory_stats) | Reset the "accumulated" (historical) stats tracked by the CUDA memory allocator. |
| [`host_memory_stats`](generated/torch.cuda.memory.host_memory_stats.html#torch.cuda.memory.host_memory_stats) | Return a dictionary of pinned (host) allocator statistics. |
| [`host_memory_stats_as_nested_dict`](generated/torch.cuda.memory.host_memory_stats_as_nested_dict.html#torch.cuda.memory.host_memory_stats_as_nested_dict) | Return the result of `host_memory_stats()` as a nested dictionary. |
| [`reset_accumulated_host_memory_stats`](generated/torch.cuda.memory.reset_accumulated_host_memory_stats.html#torch.cuda.memory.reset_accumulated_host_memory_stats) | Reset the "accumulated" (historical) stats tracked by the host memory allocator. |
| [`memory_summary`](generated/torch.cuda.memory.memory_summary.html#torch.cuda.memory.memory_summary) | Return a human-readable printout of the current memory allocator statistics for a given device. |
| [`memory_snapshot`](generated/torch.cuda.memory.memory_snapshot.html#torch.cuda.memory.memory_snapshot) | Return a snapshot of the CUDA memory allocator state across all devices. |
| [`memory_allocated`](generated/torch.cuda.memory.memory_allocated.html#torch.cuda.memory.memory_allocated) | Return the current GPU memory occupied by tensors in bytes for a given device. |
| [`max_memory_allocated`](generated/torch.cuda.memory.max_memory_allocated.html#torch.cuda.memory.max_memory_allocated) | Return the maximum GPU memory occupied by tensors in bytes for a given device. |
| [`reset_max_memory_allocated`](generated/torch.cuda.memory.reset_max_memory_allocated.html#torch.cuda.memory.reset_max_memory_allocated) | Reset the starting point in tracking maximum GPU memory occupied by tensors for a given device. |
| [`memory_reserved`](generated/torch.cuda.memory.memory_reserved.html#torch.cuda.memory.memory_reserved) | Return the current GPU memory managed by the caching allocator in bytes for a given device. |
| [`max_memory_reserved`](generated/torch.cuda.memory.max_memory_reserved.html#torch.cuda.memory.max_memory_reserved) | Return the maximum GPU memory managed by the caching allocator in bytes for a given device. |
| [`set_per_process_memory_fraction`](generated/torch.cuda.memory.set_per_process_memory_fraction.html#torch.cuda.memory.set_per_process_memory_fraction) | Set memory fraction for a process. |
| [`memory_cached`](generated/torch.cuda.memory.memory_cached.html#torch.cuda.memory.memory_cached) | Deprecated; see `memory_reserved()`. |
| [`max_memory_cached`](generated/torch.cuda.memory.max_memory_cached.html#torch.cuda.memory.max_memory_cached) | Deprecated; see `max_memory_reserved()`. |
| [`reset_max_memory_cached`](generated/torch.cuda.memory.reset_max_memory_cached.html#torch.cuda.memory.reset_max_memory_cached) | Reset the starting point in tracking maximum GPU memory managed by the caching allocator for a given device. |
| [`reset_peak_memory_stats`](generated/torch.cuda.memory.reset_peak_memory_stats.html#torch.cuda.memory.reset_peak_memory_stats) | Reset the "peak" stats tracked by the CUDA memory allocator. |
| [`reset_peak_host_memory_stats`](generated/torch.cuda.memory.reset_peak_host_memory_stats.html#torch.cuda.memory.reset_peak_host_memory_stats) | Reset the "peak" stats tracked by the host memory allocator. |
| [`caching_allocator_alloc`](generated/torch.cuda.memory.caching_allocator_alloc.html#torch.cuda.memory.caching_allocator_alloc) | Perform a memory allocation using the CUDA memory allocator. |
| [`caching_allocator_delete`](generated/torch.cuda.memory.caching_allocator_delete.html#torch.cuda.memory.caching_allocator_delete) | Delete memory allocated using the CUDA memory allocator. |
| [`get_allocator_backend`](generated/torch.cuda.memory.get_allocator_backend.html#torch.cuda.memory.get_allocator_backend) | Return a string describing the active allocator backend as set by `PYTORCH_ALLOC_CONF`. |
| [`CUDAPluggableAllocator`](generated/torch.cuda.memory.CUDAPluggableAllocator.html#torch.cuda.memory.CUDAPluggableAllocator) | CUDA memory allocator loaded from a so file. |
| [`change_current_allocator`](generated/torch.cuda.memory.change_current_allocator.html#torch.cuda.memory.change_current_allocator) | Change the currently used memory allocator to be the one provided. |
| [`MemPool`](generated/torch.cuda.memory.MemPool.html#torch.cuda.memory.MemPool) | MemPool represents a pool of memory in a caching allocator. |
| [`HostMemPool`](generated/torch.cuda.memory.HostMemPool.html#torch.cuda.memory.HostMemPool) | HostMemPool represents a pool of pinned (page-locked) host memory in the CUDA host caching allocator, with no device memory. |
| [`LocalizedAllocator`](generated/torch.cuda.memory.LocalizedAllocator.html#torch.cuda.memory.LocalizedAllocator) | Allocate physical CUDA memory on one locality domain. |

| [`caching_allocator_disabled`](generated/torch.cuda.memory.caching_allocator_disabled.html#torch.cuda.memory.caching_allocator_disabled) | Context manager that temporarily disables the CUDA caching allocator. |
| --- | --- |
| [`caching_allocator_enable`](generated/torch.cuda.memory.caching_allocator_enable.html#torch.cuda.memory.caching_allocator_enable) | Enable or disable the CUDA memory allocator. |

*class*torch.cuda.use_mem_pool(*pool*, *device=None*, ***, *no_grow=False*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/cuda/memory.py#L1922)

A context manager that routes allocations to a given pool.

Parameters:

- **pool** (*torch.cuda.MemPool**or**torch.cuda.HostMemPool*) - the pool that the
current thread's allocations route to. A `MemPool` takes
device allocations; a `HostMemPool` takes pinned host
allocations, such as `torch.empty(n, pin_memory=True)`.
- **device** ([*torch.device*](tensor_attributes.html#torch.device)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)*,**optional*) - selected device. Uses MemPool on
the current device, given by [`current_device()`](generated/torch.cuda.current_device.html#torch.cuda.current_device),
if [`device`](generated/torch.cuda.device.html#torch.cuda.device) is `None` (default). Must be `None` for a
HostMemPool.
- **no_grow** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)*,**optional*) - if `True`, an allocation that finds no
free block in the pool falls back to the enclosing allocation
scope. Not supported during [`CUDAGraph`](generated/torch.cuda.CUDAGraph.html#torch.cuda.CUDAGraph) capture,
for a HostMemPool, or for a pool with a custom allocator.
Default: `False`.

Note

This context manager makes only current thread's allocations route to
the given pool. If a new thread is spawned inside the context manager
(e.g. by calling backward) the allocations in that thread will not
route to the given pool.

Note

When used during [`CUDAGraph`](generated/torch.cuda.CUDAGraph.html#torch.cuda.CUDAGraph) capture, the graph
retains the pool until the graph is reset or destroyed. The newest of
the capture and the context wins: allocations on the capturing stream
go to the pool when the context is entered inside the capture, and to
the graph's pool when the capture is begun inside the context.

Note

Contexts that route pinned memory must be exited in reverse order, on
the thread that entered them; otherwise exiting raises an error and
changes nothing.

torch.cuda.nccl.version()[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/cuda/nccl.py#L35)

Returns the version of the NCCL.

This function returns a tuple containing the major, minor, and patch version numbers of the NCCL.
The suffix is also included in the tuple if a version suffix exists.
:returns: The version information of the NCCL.
:rtype: tuple

| [`profile`](generated/torch.cuda.profiler.profile.html#torch.cuda.profiler.profile) | Enable profiling. |
| --- | --- |
| [`start`](generated/torch.cuda.profiler.start.html#torch.cuda.profiler.start) | Starts cuda profiler data collection. |
| [`stop`](generated/torch.cuda.profiler.stop.html#torch.cuda.profiler.stop) | Stops cuda profiler data collection. |

## NVIDIA Tools Extension (NVTX)

| [`nvtx.mark`](generated/torch.cuda.nvtx.mark.html#torch.cuda.nvtx.mark) | Describe an instantaneous event that occurred at some point. |
| --- | --- |
| [`nvtx.range_push`](generated/torch.cuda.nvtx.range_push.html#torch.cuda.nvtx.range_push) | Push a range onto a stack of nested range span. |
| [`nvtx.range_pop`](generated/torch.cuda.nvtx.range_pop.html#torch.cuda.nvtx.range_pop) | Pop a range off of a stack of nested range spans. |
| [`nvtx.range`](generated/torch.cuda.nvtx.range.html#torch.cuda.nvtx.range) | Context manager / decorator that pushes an NVTX range at the beginning of its scope, and pops it at the end. |
| [`nvtx.range_end`](generated/torch.cuda.nvtx.range_end.html#torch.cuda.nvtx.range_end) | Mark the end of a range for a given range_id. |
| [`nvtx.range_start`](generated/torch.cuda.nvtx.range_start.html#torch.cuda.nvtx.range_start) | Mark the start of a range with string message. |

## Jiterator (beta)

| [`jiterator._create_jit_fn`](generated/torch.cuda.jiterator._create_jit_fn.html#torch.cuda.jiterator._create_jit_fn) | Create a jiterator-generated cuda kernel for an elementwise op. |
| --- | --- |
| [`jiterator._create_multi_output_jit_fn`](generated/torch.cuda.jiterator._create_multi_output_jit_fn.html#torch.cuda.jiterator._create_multi_output_jit_fn) | Create a jiterator-generated cuda kernel for an elementwise op that supports returning one or more outputs. |

## TunableOp

Some operations could be implemented using more than one library or more than
one technique. For example, a GEMM could be implemented for CUDA or ROCm using
either the cublas/cublasLt libraries or hipblas/hipblasLt libraries,
respectively. How does one know which implementation is the fastest and should
be chosen? That's what TunableOp provides. Certain operators have been
implemented using multiple strategies as Tunable Operators. At runtime, all
strategies are profiled and the fastest is selected for all subsequent
operations.

See the [documentation](cuda.tunable.html) for information on how to use it.

## Stream Sanitizer (prototype)

CUDA Sanitizer is a prototype tool for detecting synchronization errors between streams in PyTorch.
See the [documentation](cuda._sanitizer.html) for information on how to use it.

## GPUDirect Storage (prototype)

The APIs in `torch.cuda.gds` provide thin wrappers around certain cuFile APIs that allow
direct memory access transfers between GPU memory and storage, avoiding a bounce buffer in the CPU. See the
[cufile api documentation](https://docs.nvidia.com/gpudirect-storage/api-reference-guide/index.html#cufile-io-api)
for more details.

These APIs can be used with CUDA 12.6 or newer. In order to use these APIs, one must
ensure that their system is appropriately configured to use GPUDirect Storage per the
[GPUDirect Storage documentation](https://docs.nvidia.com/gpudirect-storage/troubleshooting-guide/contents.html).

On ROCm, the same APIs are backed by [hipFile](https://rocm.docs.amd.com/projects/hipFile/en/latest/)
rather than cuFile and require ROCm 7.14 or newer. The hipFile entry points and the ROCm system
configuration steps, which differ from the CUDA ones, are covered in
[hipFile (GPUDirect Storage)](notes/hip.html#rocm-gds).

See the docs for [`GdsFile`](generated/torch.cuda.gds.GdsFile.html#torch.cuda.gds.GdsFile) for an example of how to use these.

[`load_storage()`](generated/torch.cuda.gds.GdsFile.html#torch.cuda.gds.GdsFile.load_storage) and [`save_storage()`](generated/torch.cuda.gds.GdsFile.html#torch.cuda.gds.GdsFile.save_storage)
first wait for the work already enqueued on the current stream, then block the host until the
transfer completes. [`load_storage_async()`](generated/torch.cuda.gds.GdsFile.html#torch.cuda.gds.GdsFile.load_storage_async)
and [`save_storage_async()`](generated/torch.cuda.gds.GdsFile.html#torch.cuda.gds.GdsFile.save_storage_async) are instead enqueued on the current stream
and return without waiting, and follow the usual [stream semantics](notes/cuda.html#cuda-stream-semantics).
All four raise an error during CUDA graph capture.

| [`is_available`](generated/torch.cuda.gds.is_available.html#torch.cuda.gds.is_available) | Return `True` if GPUDirect Storage (GDS) support is built in. |
| --- | --- |
| [`gds_register_buffer`](generated/torch.cuda.gds.gds_register_buffer.html#torch.cuda.gds.gds_register_buffer) | Registers a storage on a CUDA device as a GDS buffer. |
| [`gds_deregister_buffer`](generated/torch.cuda.gds.gds_deregister_buffer.html#torch.cuda.gds.gds_deregister_buffer) | Deregisters a previously registered GDS buffer. |
| [`GdsFile`](generated/torch.cuda.gds.GdsFile.html#torch.cuda.gds.GdsFile) | Wrapper around a file registered with the GPUDirect Storage (GDS) driver. |

## Green Contexts (experimental)

[`GreenContext`](generated/torch.cuda.green_contexts.GreenContext.html#torch.cuda.green_contexts.GreenContext) supports SM partitioning,
workqueue configuration, or both for CUDA execution. Green contexts require
CUDA user-mode driver and `cuda.bindings` 12.8+;
splitting and workqueue configuration require 13.1+, locality domains and
localized allocations require 13.4+, and supplemental locality-domain SMs require
13.5+. These are runtime requirements, not requirements to rebuild PyTorch.
See the [cuda.bindings installation instructions](https://nvidia.github.io/cuda-python/).
The loaded CUDA user-mode driver must also provide the required APIs; upgrading
the bindings alone does not upgrade it. If the system's user-mode driver is too
old, install the corresponding `cuda-compat` package for a supported GPU/kernel-driver
combination and prepend its library directory to `LD_LIBRARY_PATH` before
starting Python. For 13.5 functionality, use `cuda-compat-13-5` and bindings 13.5+:

```
python -m pip install 'cuda-bindings>=13.5,<14'
LD_LIBRARY_PATH=/path/to/cuda-13.5/compat${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH} python your_program.py
```

Replace the path with the installed or extracted compat library directory.
No compat override is needed when the system-installed user-mode driver already
supports the required APIs.

### Partitioning and execution

Create disjoint groups in one operation, then run work on their streams:

```
from torch.cuda.green_contexts import GreenContext

a, b = GreenContext.split(num_sms=(8, 16), coscheduled_sm_count=2, device_id=0)
stream = a.Stream()
with torch.cuda.stream(stream):
 x = torch.ones(32, device="cuda:0")
stream.synchronize()
```

Use CUDA events to order work across streams, as with other custom streams.
Partitioning does not reserve SMs against other contexts or guarantee concurrent
execution. Use [`split()`](generated/torch.cuda.green_contexts.SMPartition.html#torch.cuda.green_contexts.SMPartition.split) to retain the
remainder or manage partitions directly; its API documentation describes
subdivision, co-scheduling constraints, discovery, and backfill.

### Locality domains

On multi-domain GPUs, select groups by locality domain. With user-mode driver and
bindings 13.5+, `include_supplemental_sms=True` also selects eligible domain-owned SMs
beyond the nominal count. Per-domain group sizes can therefore be uneven:

```
from torch.cuda.green_contexts import get_num_locality_domains

contexts = GreenContext.split(
 locality_domain_ids=tuple(range(get_num_locality_domains(0))),
 coscheduled_sm_count=2,
 include_supplemental_sms=True,
 device_id=0,
)
```

Use [`is_localization_supported()`](generated/torch.cuda.green_contexts.is_localization_supported.html#torch.cuda.green_contexts.is_localization_supported) to check
capability and [`get_num_sms_per_locality_domain()`](generated/torch.cuda.green_contexts.get_num_sms_per_locality_domain.html#torch.cuda.green_contexts.get_num_sms_per_locality_domain)
for the nominal SM count; each context's `sm_count` reports its actual allocation.
See the API docs for per-group options, query initialization/fork behavior, and
locality guarantees when using `backfill`.

Green-context streams also work with
[`execute_on_streams()`](generated/torch.cuda.execute_on_streams.html#torch.cuda.execute_on_streams) for fork/join execution.

### Localized allocations

On multi-domain GPUs, `LocalizedAllocator` selects physical
memory from a locality domain. Pair it with a `MemPool` to
cache allocations:

```
with torch.cuda.device(0):
 allocator = torch.cuda.LocalizedAllocator(0, device="cuda:0")
 pool = torch.cuda.MemPool(allocator=allocator.allocator())
 with torch.cuda.use_mem_pool(pool, device="cuda:0"):
 x = torch.ones(1024, device="cuda:0")
```

Allocation locality does not localize execution; use a green-context stream when
both are needed. Use the allocator only on its owning device, and keep contexts,
pools, and tensors alive until their GPU work completes. The allocator API docs
cover ownership and cleanup behavior.

| [`GreenContext`](generated/torch.cuda.green_contexts.GreenContext.html#torch.cuda.green_contexts.GreenContext) | Wrapper around a CUDA green context. |
| --- | --- |
| [`SMPartition`](generated/torch.cuda.green_contexts.SMPartition.html#torch.cuda.green_contexts.SMPartition) | An SM resource selected by CUDA, with its device and allocation metadata. |
| [`get_num_locality_domains`](generated/torch.cuda.green_contexts.get_num_locality_domains.html#torch.cuda.green_contexts.get_num_locality_domains) | Return the device's locality-domain count reported by CUDA. |
| [`get_num_sms_per_locality_domain`](generated/torch.cuda.green_contexts.get_num_sms_per_locality_domain.html#torch.cuda.green_contexts.get_num_sms_per_locality_domain) | Return CUDA's nominal SM count per locality domain, excluding supplemental SMs. |
| [`is_localization_supported`](generated/torch.cuda.green_contexts.is_localization_supported.html#torch.cuda.green_contexts.is_localization_supported) | Return whether the software supports localization on a multi-domain GPU. |

torch.cuda.nccl.is_available(*tensors*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/cuda/nccl.py#L14)

This package adds support for NVIDIA Tools Extension (NVTX) used in profiling.