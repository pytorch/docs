# torch.nn.functional.flex_scaled_mm

torch.nn.functional.flex_scaled_mm(*mat_a*, *mat_b*, *scale_a*, *scale_recipe_a*, *scale_b*, *scale_recipe_b*, *swizzle_a=None*, *swizzle_b=None*, ***, *output_dtype=torch.bfloat16*, *epilogue_fn*, *kernel_options=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/nn/functional.py#L8060)

Scaled matrix multiply with a custom fusible epilogue.

Warning

This function is currently in beta and its API may change in future
releases.

Computes `epilogue_fn(scaled_mm(mat_a, mat_b, ...))` and fuses
`epilogue_fn` into the scaled GEMM epilogue under [`torch.compile()`](torch.compile.html#torch.compile).
In eager mode, this runs the unfused dense reference via [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm).

The first eight arguments match [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm) (without `bias` -
express bias addition inside `epilogue_fn` instead - and with
`output_dtype` keyword-only so positional calls cannot collide with
`scaled_mm`'s `bias` slot). Currently supported recipes are MXFP8
(`ScalingType.BlockWise1x32`) and NVFP4 (`ScalingType.BlockWise1x16`,
with optional `ScalingType.TensorWise` scales using
`SwizzleType.NO_SWIZZLE`), with `SwizzleType.SWIZZLE_32_4_4` on both
block scales. Execution requires `backend="QUACK"` (which `"AUTO"`
selects by default); compiled execution requires a non-Windows
SM100-SM11x NVIDIA GPU with CuTeDSL installed.

See [`flex_mm()`](torch.nn.functional.flex_mm.html#torch.nn.functional.flex_mm) for `epilogue_fn` capture/multi-output rules and
autograd behavior.

Parameters:

- **mat_a** ([*Tensor*](../tensors.html#torch.Tensor)) - First quantized 2-D operand.
- **mat_b** ([*Tensor*](../tensors.html#torch.Tensor)) - Second quantized 2-D operand.
- **scale_a** ([*Tensor*](../tensors.html#torch.Tensor)*|*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[*[*Tensor*](../tensors.html#torch.Tensor)*]*) - Decoding scale tensor(s) for `mat_a`.
- **scale_recipe_a** (*ScalingType**|*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[**ScalingType**]*) - Scaling recipe for
`mat_a`.
- **scale_b** ([*Tensor*](../tensors.html#torch.Tensor)*|*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[*[*Tensor*](../tensors.html#torch.Tensor)*]*) - Decoding scale tensor(s) for `mat_b`.
- **scale_recipe_b** (*ScalingType**|*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[**ScalingType**]*) - Scaling recipe for
`mat_b`.
- **swizzle_a** (*SwizzleType**|*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[**SwizzleType**]**,**optional*) - Scale swizzle
pattern for `scale_a` (required for all currently supported
recipes; default `None` preserves [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm) parity).
- **swizzle_b** (*SwizzleType**|*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[**SwizzleType**]**,**optional*) - Scale swizzle
pattern for `scale_b` (required for all currently supported
recipes; default `None` preserves [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm) parity).
- **output_dtype** ([*torch.dtype*](../tensor_attributes.html#torch.dtype)*,**optional*) - Output dtype of the scaled GEMM
passed to `epilogue_fn`. Default: `torch.bfloat16`.
- **epilogue_fn** (*Callable**[**[*[*Tensor*](../tensors.html#torch.Tensor)*]**,*[*Tensor*](../tensors.html#torch.Tensor)*|*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*Tensor*](../tensors.html#torch.Tensor)*,**...**]**]*) - Pure
PyTorch function applied to the scaled GEMM output tensor.
- **kernel_options** ([*FlexGemmKernelOptions*](../nn.functional.html#torch.nn.functional.FlexGemmKernelOptions)*,**optional*) - Backend and kernel
configuration options. Defaults to `{"backend": "AUTO"}`
(resolving to `"QUACK"`).

Returns:

Output tensor (or tuple of tensors)
returned by `epilogue_fn`.

Return type:

[Tensor](../tensors.html#torch.Tensor) | [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), ...]