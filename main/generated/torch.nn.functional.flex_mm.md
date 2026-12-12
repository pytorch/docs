# torch.nn.functional.flex_mm

torch.nn.functional.flex_mm(*mat_a*, *mat_b*, ***, *epilogue_fn*, *kernel_options=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/nn/functional.py#L7956)

Matrix multiply with a custom fusible epilogue: `epilogue_fn(torch.mm(mat_a, mat_b))`.

Warning

This function is currently in beta and its API may change in future
releases.

Under [`torch.compile()`](torch.compile.html#torch.compile) with the `"QUACK"` backend, Inductor fuses
supported `epilogue_fn` graphs directly into the GEMM kernel epilogue
(evaluating on the FP32 accumulator before casting, without materializing
the intermediate GEMM output in global memory). With `"TRITON"`, lowering
falls through to ordinary Inductor compilation. In eager mode, this
executes the unfused dense reference `epilogue_fn(torch.mm(mat_a, mat_b))`
on the rounded GEMM output.

`epilogue_fn` takes the single GEMM accumulator tensor and returns either
a single output [`Tensor`](../tensors.html#torch.Tensor) or a tuple of tensors (for example,
fused reductions or pre-activation values). Captured tensors commonly match
the GEMM output shape `[M, N]` or broadcast as `[1, N]`, `[M, 1]`,
`[1, 1]`, or 1-D `[N]` (and `w[:, None]` for `[M, 1]`).

Note

Autograd is not built into FlexGEMM. Calling `.backward()` on
outputs requiring gradients raises [`NotImplementedError`](https://docs.python.org/3/builtins/exceptions.html#NotImplementedError) (in
eager mode, tensors captured only by `epilogue_fn` detach silently
instead). Wrap forward and backward passes in a custom
[`torch.autograd.Function`](../autograd.html#torch.autograd.Function) when training.

Parameters:

- **mat_a** ([*Tensor*](../tensors.html#torch.Tensor)) - Left 2-D matrix of shape `[M, K]`.
- **mat_b** ([*Tensor*](../tensors.html#torch.Tensor)) - Right 2-D matrix of shape `[K, N]`.
- **epilogue_fn** (*Callable**[**[*[*Tensor*](../tensors.html#torch.Tensor)*]**,*[*Tensor*](../tensors.html#torch.Tensor)*|*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*Tensor*](../tensors.html#torch.Tensor)*,**...**]**]*) - Pure
PyTorch function applied to the GEMM output tensor.
- **kernel_options** ([*FlexGemmKernelOptions*](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions)*,**optional*) - Backend and kernel
configuration options. See [`FlexGemmKernelOptions`](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions) for
default backend selection.

Returns:

Output tensor (or tuple of tensors)
returned by `epilogue_fn`.

Return type:

[Tensor](../tensors.html#torch.Tensor) | [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), ...]

Example:

```
>>> a = torch.randn(128, 256, device="cuda", dtype=torch.bfloat16)
>>> b = torch.randn(256, 128, device="cuda", dtype=torch.bfloat16)
>>> bias = torch.randn(128, device="cuda", dtype=torch.bfloat16)
>>> fn = torch.compile(
... lambda x, y: torch.nn.functional.flex_mm(
... x, y, epilogue_fn=lambda acc: torch.relu(acc + bias)
... )
... )
>>> out = fn(a, b)
```