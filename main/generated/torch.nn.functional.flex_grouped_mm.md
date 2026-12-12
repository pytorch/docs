# torch.nn.functional.flex_grouped_mm

torch.nn.functional.flex_grouped_mm(*mat_a*, *mat_b*, ***, *offs*, *epilogue_fn*, *kernel_options=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/nn/functional.py#L8140)

Grouped matrix multiply with a custom fusible epilogue.

Warning

This function is currently in beta and its API may change in future
releases.

Computes `epilogue_fn(grouped_mm(mat_a, mat_b, offs=offs))`, fusing
supported epilogues into the grouped GEMM epilogue under `"QUACK"` (and
lowering through ordinary Inductor compilation under `"TRITON"`).
In eager mode, this runs the unfused dense reference
`epilogue_fn(grouped_mm(mat_a, mat_b, offs=offs))`. With `"QUACK"`,
operands must be matching `bfloat16` or `float16`: variable-length-M
expects 2-D k-major `mat_a` (`stride(-1) == 1`) and 3-D `mat_b`;
variable-length-K expects 2-D m-major `mat_a` (`stride(-2) == 1`) and
2-D n-major `mat_b` (`stride(-1) == 1`), producing shape
`[num_groups, M, N]` with support for full-shape captures of that rank.
See [`flex_mm()`](torch.nn.functional.flex_mm.html#torch.nn.functional.flex_mm) for general epilogue rules and autograd behavior.

Parameters:

- **mat_a** ([*Tensor*](../tensors.html#torch.Tensor)) - Left operand (2-D for variable-length M or K).
- **mat_b** ([*Tensor*](../tensors.html#torch.Tensor)) - Right operand (3-D for variable-length M, or 2-D for
variable-length K).
- **offs** ([*Tensor*](../tensors.html#torch.Tensor)) - 1-D `int32` cumulative group end-offset tensor.
- **epilogue_fn** (*Callable**[**[*[*Tensor*](../tensors.html#torch.Tensor)*]**,*[*Tensor*](../tensors.html#torch.Tensor)*|*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*Tensor*](../tensors.html#torch.Tensor)*,**...**]**]*) - Pure
PyTorch function applied to the grouped GEMM output tensor.
- **kernel_options** ([*FlexGemmKernelOptions*](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions)*,**optional*) - Backend and kernel
configuration options. See [`FlexGemmKernelOptions`](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions) for
default backend selection.

Returns:

Output tensor (or tuple of tensors)
returned by `epilogue_fn`.

Return type:

[Tensor](../tensors.html#torch.Tensor) | [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), ...]