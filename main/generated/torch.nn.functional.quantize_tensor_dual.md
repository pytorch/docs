# torch.nn.functional.quantize_tensor_dual

torch.nn.functional.quantize_tensor_dual(*input*, ***, *dim*, *scaling_type*, *qdata_dtype*, *scaling_algorithm*, *swizzle_type*, *scaling_type_use_square_block_size=False*, *precalculated_scale=None*) → [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor)][[source]](https://github.com/pytorch/pytorch/blob/ae3ed2f96d0b17840bcdc0be9809220d4a22e8f8/torch/nn/functional.py#L7517)

Subdivide `input` into 2D regions of `scaling_type` along the axes
specified in `dim` as well as `dim[::-1]`, then quantize according to
`scaling_algorithm` and `qdata_dtype` and return
`(qdata0, scale0, qdata1, scale1)` for use with [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm).

See [`quantize_tensor()`](torch.nn.functional.quantize_tensor.html#torch.nn.functional.quantize_tensor) to quantize along only one direction.

Automatic autograd is not supported for this op, users are encouraged to define
their own derivative.

This implementation currently requires an NVIDIA SM100 or newer GPU and the optional
`nvidia-cutlass-dsl` and `apache-tvm-ffi` packages. The hardware support may
expand in the future.

Parameters:

- **input** ([*Tensor*](../tensors.html#torch.Tensor)) - Tensor with at least two dimensions and dtype
`float16`, `bfloat16`, or `float32`. NVFP4 currently requires
both selected axes to be divisible by 32.
- **dim** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*int*](https://docs.python.org/3/builtins/functions.html#int)*,*[*int*](https://docs.python.org/3/builtins/functions.html#int)*]*) - Ordered outer and inner quantization axes.
- **scaling_type** (*ScalingType*) - The size of the local region corresponding to
a single inner scale, as well as the layout of the output inner scale.
Currently supported values: `ScalingType.BlockWise1x32` for MXFP
and `ScalingType.BlockWise1x16` for NVFP4.
- **qdata_dtype** ([`torch.dtype`](../tensor_attributes.html#torch.dtype)) - The dtype of the resulting quantized
data. Currently supported values: `torch.float8_e4m3fn` and
`torch.float4_e2m1fn_x2`. Special value handling is format dependent.
For example, for `mxfp8` an input
`NaN` or `Inf` makes every quantized value sharing its scale `NaN`;
all-zero blocks quantize to zero. For `mxfp4`, an input `NaN` or
`Inf` produces a NaN scale and quantized values of +6 throughout
the block (packed bytes `0x77`).
- **scaling_algorithm** ([*ScalingAlgorithm*](torch.nn.functional.ScalingAlgorithm.html#torch.nn.functional.ScalingAlgorithm)) - The algorithm to convert from a
local region of the `input` (with its size specified by `scaling_type`)
to the inner scale and inverse inner scale corresponding to that region.
Currently supported values: `ScalingAlgorithm.MXFP_E8M0_RU` and
`ScalingAlgorithm.NVFP4_E4M3_RN`.
- **swizzle_type** (*SwizzleType*) - The swizzle to apply to output inner scale.
Currently supported values: `SwizzleType.SWIZZLE_32_4_4`.
- **scaling_type_use_square_block_size** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)*,**optional*) - When `True`,
modify the size of the local region corresponding to a single scale
value to be a square (for example, modify `1x32` to be `32x32`).
Square scaling is supported only for `mxfp8`.
Note that the output scale size is still controlled by `scaling_type`
and `swizzle_type`. Default: `False`.
- **precalculated_scale** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[*[*Tensor*](../tensors.html#torch.Tensor)*] or*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[*[*Tensor*](../tensors.html#torch.Tensor)*]**,*[*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[*[*Tensor*](../tensors.html#torch.Tensor)*]**]**,**optional*) - Supplied decoding scales. For NVFP4, pass one list to share a scale
across both orientations, or a pair of lists for the first and
reverse outputs, in that order. Each list must contain one FP32 tensor.
Each tensor must be on the input device and broadcastable to `input`,
with singleton dimensions along both axes in `dim`. For example,
`(B, 1, 1)` supplies one scale per plane for input `(B, M, K)`
and `dim=(1, 2)`. Reconstruction is `qdata * block_scale * supplied_scale`;
the same supplied scale can be used with [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm).
The supplied outer scale must be nonnegative or NaN. The result is
unspecified for nonfinite scales and for a zero scale on a nonzero
plane. See [`quantize_tensor()`](torch.nn.functional.quantize_tensor.html#torch.nn.functional.quantize_tensor) for how to compute the supplied scale.
MXFP formats require `None`. Default: `None`.

Returns:

`(qdata, scale, qdata_reverse, scale_reverse)`.

With square scaling, `qdata` and `qdata_reverse` contain identical
values with different strides; the scale tensors retain their respective
swizzled layouts.
For example, for input of shape `(M, K)` and the
`mxfp8` format, both quantized tensors have shape `(M, K)`.
When `dim=(0, 1)`, the dim-K result is contiguous; the dim-M result has strides
`(1, M)`. Their E8M0 scales have shapes `(1, L)` and
`(L, 1)`, respectively, where
`L = 512 * ceil(M / 128) * ceil(K / 128)`. For `mxfp4` and
`dim=(0, 1)`, qdata shapes are `(M, K // 2)` and `(M // 2, K)`,
with strides `(K // 2, 1)` and `(1, M // 2)`. Each packs pairs
along its quantized axis, first value in the low nibble; the scale
shapes are unchanged. NVFP4 uses the same qdata packing as MXFP4
and returns `torch.float8_e4m3fn` block scales. In the axis order of
each result pair, the scale shape is `(1, L)`, with
`L = 512 * ceil(outer / 128) * ceil(inner / 64)`. The reverse pair
uses `dim[::-1]` for `(outer, inner)`. Reversing `dim` reverses
the result pairs.

Return type:

[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor)]

Examples:

```
>>> import torch
>>> import torch.nn.functional as F
>>> x = torch.randn(128, 128, device="cuda", dtype=torch.bfloat16)
>>> mxfp8_kwargs = dict(
... scaling_type=F.ScalingType.BlockWise1x32,
... qdata_dtype=torch.float8_e4m3fn,
... scaling_algorithm=F.ScalingAlgorithm.MXFP_E8M0_RU,
... swizzle_type=F.SwizzleType.SWIZZLE_32_4_4,
... )
>>> # mxfp8 dim-km with swizzled scales
>>> qdata_k, scale_k, qdata_m, scale_m = F.quantize_tensor_dual(x, dim=(-2, -1), **mxfp8_kwargs)
>>> mxfp4_kwargs = dict(
... scaling_type=F.ScalingType.BlockWise1x32,
... qdata_dtype=torch.float4_e2m1fn_x2,
... scaling_algorithm=F.ScalingAlgorithm.MXFP_E8M0_RU,
... swizzle_type=F.SwizzleType.SWIZZLE_32_4_4,
... )
>>> qdata_k, scale_k, qdata_m, scale_m = F.quantize_tensor_dual(x, dim=(-2, -1), **mxfp4_kwargs)
>>> outer_scale = x.float().abs().amax(dim=(-2, -1), keepdim=True) / (6 * 448)
>>> nvfp4_kwargs = dict(
... scaling_type=F.ScalingType.BlockWise1x16,
... qdata_dtype=torch.float4_e2m1fn_x2,
... scaling_algorithm=F.ScalingAlgorithm.NVFP4_E4M3_RN,
... swizzle_type=F.SwizzleType.SWIZZLE_32_4_4,
... precalculated_scale=[outer_scale],
... )
>>> qdata_k, scale_k, qdata_m, scale_m = F.quantize_tensor_dual(x, dim=(-2, -1), **nvfp4_kwargs)
```