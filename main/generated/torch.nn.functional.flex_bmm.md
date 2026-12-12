# torch.nn.functional.flex_bmm

torch.nn.functional.flex_bmm(*mat_a*, *mat_b*, ***, *epilogue_fn*, *kernel_options=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/nn/functional.py#L8019)

Batched matrix multiply with a custom fusible epilogue: `epilogue_fn(torch.bmm(mat_a, mat_b))`.

Warning

This function is currently in beta and its API may change in future
releases.

Under [`torch.compile()`](torch.compile.html#torch.compile) with `"QUACK"`, Inductor fuses supported
epilogues into the batched GEMM epilogue (evaluating on the FP32
accumulator); `"TRITON"` lowers through ordinary Inductor compilation.
In eager mode, this runs the unfused dense reference
`epilogue_fn(torch.bmm(mat_a, mat_b))`.

With the `"QUACK"` backend, `flex_bmm` supports pointwise epilogues on
the GEMM accumulator; captured tensor reads, auxiliary outputs, and fused
reductions are currently supported only on [`flex_mm()`](torch.nn.functional.flex_mm.html#torch.nn.functional.flex_mm),
[`flex_scaled_mm()`](torch.nn.functional.flex_scaled_mm.html#torch.nn.functional.flex_scaled_mm), and [`flex_grouped_mm()`](torch.nn.functional.flex_grouped_mm.html#torch.nn.functional.flex_grouped_mm). See [`flex_mm()`](torch.nn.functional.flex_mm.html#torch.nn.functional.flex_mm)
for autograd behavior.

Parameters:

- **mat_a** ([*Tensor*](../tensors.html#torch.Tensor)) - Left 3-D tensor of shape `[B, M, K]`.
- **mat_b** ([*Tensor*](../tensors.html#torch.Tensor)) - Right 3-D tensor of shape `[B, K, N]`.
- **epilogue_fn** (*Callable**[**[*[*Tensor*](../tensors.html#torch.Tensor)*]**,*[*Tensor*](../tensors.html#torch.Tensor)*|*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*Tensor*](../tensors.html#torch.Tensor)*,**...**]**]*) - Pure
PyTorch function applied to the batched GEMM output tensor.
- **kernel_options** ([*FlexGemmKernelOptions*](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions)*,**optional*) - Backend and kernel
configuration options. See [`FlexGemmKernelOptions`](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions) for
default backend selection.

Returns:

Output tensor (or tuple of tensors)
returned by `epilogue_fn`.

Return type:

[Tensor](../tensors.html#torch.Tensor) | [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), ...]