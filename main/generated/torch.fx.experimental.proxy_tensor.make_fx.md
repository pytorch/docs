# torch.fx.experimental.proxy_tensor.make_fx

torch.fx.experimental.proxy_tensor.make_fx(*f*, *decomposition_table=None*, *tracing_mode='real'*, *_allow_non_fake_inputs=False*, ***, *pre_dispatch=False*, *record_module_stack=False*, *_allow_fake_constant=False*, *_error_on_data_dependent_ops=True*, *record_stack_traces=False*, *proxy_module_inputs=False*, *_disable_torch_fn_metadata_mode=False*, *dynamic_shapes=None*, *allow_missing_kernels=True*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/fx/experimental/proxy_tensor.py#L3644)

Given a function f, return a new function which when executed with valid
arguments to f, returns an FX GraphModule representing the set of operations that
were executed during the course of execution.

If record_stack_traces is True, the stack trace will be preserved on node.meta["stack_trace"]

By default, post-dispatch traces without an explicit decomposition_table
rewrite detach to alias. Re-differentiating the returned graph does not
preserve those detach calls as autograd gradient cuts; pass an explicit
decomposition_table or use pre_dispatch=True if exact detach nodes are needed.

`tracing_mode`:

- `"real"`: no fakification, traces with real tensors.
- `"cuda_graph"`: trace with real tensors inside a temporary CUDA graph
capture on one device, so CUDA work is recorded and discarded while
Python and CPU side effects still happen. All GPU work must
participate in the capture, and the function cannot read a CUDA
tensor's value on the CPU. Every captured kernel and memory launch
must come from a recorded operator; launches that bypass the
dispatcher are reported with their Python launch sites, as a
RuntimeWarning by default or an error with
`allow_missing_kernels=False`. Requires CUDA and CUPTI 13.5+,
cupti-python and cuda-bindings, and raises if another CUPTI client
already holds CUPTI (e.g. an earlier stock torch.profiler CUDA
session). TODO: attribute launches inside higher-order operators.
- `"fake"`: tensors become FakeTensors. By default all dims are
static (concrete); if `dynamic_shapes` is set, the spec
controls which dims become unbacked symbolic sizes -- everything
not declared by the spec stays static.
- `"symbolic"`: tensors become FakeTensors and **every dim becomes a
backed symbolic size**. NOTE: using backed symbols this way is generally
**not recommended and not sound** -- backed symbols come with assumptions
and can be constrained by guards silently. Kept for backward compatibility.
Prefer `"fake"` + `dynamic_shapes` to declare dynamism explicitly with
unbacked symbols.

Return type:

[*Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[...], [*GraphModule*](../fx.html#torch.fx.GraphModule)]