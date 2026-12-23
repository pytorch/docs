# torch.compiler.nested_compile_region

torch.compiler.nested_compile_region(*fn=None*, ***, *options=None*, *max_reuse_entries=8*, *reuse_hash_fn=None*)[[source]](https://github.com/pytorch/pytorch/blob/bd81eba9f6b90faa8cb87936237022e029ec2588/torch/compiler/__init__.py#L959)

Tells **``torch.compile``** that the marked set of operations forms a nested
compile region (which is often repeated in the full model) whose code can be
compiled once and safely reused. `nested_compile_region` can also be used
as a decorator.

During **``torch.compile``** tracing, the compiler applies *hierarchical
compilation* with `nested_compile_region`: it emits optimized code for the
marked region the first time it is encountered and re-emits (or "stamps
out") the previously compiled code on every subsequent invocation. This can
substantially reduce overall compile time for deeply-stacked,
structurally-identical components such as the transformer layers of a
large-language-model (LLM).

Outside a `torch.compile` context--i.e., in standard eager execution--the
call is a no-op, so existing workflows remain unaffected.

Note that `nested_compile_region` **does not** promise that a region will
be compiled exactly once. If the compiler detects that new input conditions
(shape, dtype, device, stride, globals, autocast state etc.) make the cached
version invalid to reuse, it will transparently re-compile the region. Using it is
therefore *safe*: correctness is always preserved, and you pay the extra
compilation cost only when required.

Parameters:

- **fn** - The function to wrap
- **options** (*NestedCompileRegionOptions**|**None*) - Optional compilation options for the subgraph. Construct them
with `get_invoke_subgraph_compile_options` from
`torch._higher_order_ops.invoke_subgraph`. Its
`fw_inductor_config_patches` argument is stored as
`inductor_config_patches`; its `bw_inductor_config_patches`
argument retains the same name. Both mappings accept only the
Inductor config keys `combo_kernels`, `fallback_by_default`, `max_autotune`, `max_autotune_foreach`, `max_autotune_gemm`, `max_autotune_pointwise`, `max_autotune_reduction`.
Warning: this is an experimental feature under development and
not ready for use yet.
- **max_reuse_entries** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Maximum number of reuse cache entries per function
and autocast state before raising an error. If this limit is hit,
guards keep failing across invocations and hierarchical compilation
is not effective.
- **reuse_hash_fn** - Optional callable that takes the same `*args, **kwargs`
as the wrapped function and returns an integer hash key. When
provided, Dynamo traces this function to obtain a constant integer
and uses it as the cache key for subgraph reuse, bypassing the
automatic fingerprint/guard machinery. Two calls that produce the
same hash key under the same autocast state reuse the same cached
subgraph. The hash function must be fully traceable (no graph
breaks) and must return a constant integer.