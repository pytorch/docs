# torch.nn.functional.quantize_tensor

torch.nn.functional.quantize_tensor(*input*, ***, *dim*, *scaling_type*, *qdata_dtype*, *scaling_algorithm*, *swizzle_type*, *scaling_type_use_square_block_size=False*, *precalculated_scale=None*) → [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor)][[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/nn/functional.py#L7342)

Subdivide `input` into 2D regions of `scaling_type` along the axes
specified in `dim`, then quantize according to `scaling_algorithm`
and `qdata_dtype` and return `(qdata, scale)` for use with
[`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm).
Currently supported formats: `mxfp8`, `mxfp4`, and `nvfp4`. See the code samples
below for how to configure supported formats.

For input shape `(B, M, K)`, `dim=(1, 2)`, and
`swizzle_type=SwizzleType.SWIZZLE_32_4_4`, the output scale shape is
`(B, 1, L)`. For MXFP, `L = ceil_div(M, 128) * ceil_div(K, 128) * 32 * 16`.
For NVFP4, `L = ceil_div(M, 128) * ceil_div(K, 64) * 32 * 16`.

Both outputs preserve the axis positions of the input. For both outputs,
the quantization axes from `dim` form contiguous slices when viewed
in `dim=(outer, inner)` order, with the inner dim varying the fastest
and outer next-fastest. For example:

- `mxfp8` unswizzled quantization of input shaped `(M, K)` with
strides `(K, 1)` and `dim=(0, 1)` will result in `qdata` with
shape `(M, K)` and strides `(K, 1)`, and `scale` with
shape `(M, K // 32)` and strides `(K // 32, 1)`.
- `mxfp8` swizzled quantization of input shaped `(M, K)` with
strides `(K, 1)` and `dim=(1, 0)` will result in `qdata` with
shape `(M, K)` and strides `(1, M)`, and `scale` with
shape `(L, 1)` and strides `(1, L)`, with `L` being
swizzle-specific.
- `mxfp8` swizzled quantization of input shaped `(K, M)` with
strides `(1, K)` and `dim=(0, 1)` will result in `qdata` with
shape `(K, M)` and strides `(M, 1)`, and `scale` with
shape `(1, L)` and strides `(L, 1)`, with `L` being
swizzle-specific.
- `mxfp8` swizzled quantization of input shaped `(B, K, N)` with
strides `(N * K, 1, K)` and `dim=(2, 1)` will result in `qdata`
with shape `(B, K, N)` and strides `(N * K, 1, K)` and `scale`
with shape `(B, L, 1)` and strides `(L, 1, L)`, with `L` being
swizzle-specific.

Automatic autograd is not supported for this op, users are encouraged to define
their own derivative.

This implementation currently requires an NVIDIA SM100 or newer GPU and the optional
`nvidia-cutlass-dsl` and `apache-tvm-ffi` packages. The hardware support may
expand in the future.

Parameters:

- **input** ([*Tensor*](../tensors.html#torch.Tensor)) - Tensor with at least two dimensions and dtype
`float16`, `bfloat16`, or `float32`. NVFP4 currently requires
the quantized axis to be divisible by 32.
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
Currently supported values: `SwizzleType.NO_SWIZZLE` and
`SwizzleType.SWIZZLE_32_4_4`.
- **scaling_type_use_square_block_size** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)*,**optional*) - When `True`,
modify the size of the local region corresponding to a single scale
value to be a square (for example, modify `1x32` to be `32x32`).
Square scaling is supported only for `mxfp8`.
Note that the output scale size is still controlled by `scaling_type`
and `swizzle_type`. If this flag is `True`, currently only
`SwizzleType.SWIZZLE_32_4_4` is supported. Default: `False`.
- **precalculated_scale** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*[*[*Tensor*](../tensors.html#torch.Tensor)*]**,**optional*) - Supplied decoding scales.
NVFP4 requires a list containing one FP32 tensor.
Each tensor must be on the input device and broadcastable to `input`,
with singleton dimensions along both axes in `dim`. For example,
`(B, 1, 1)` supplies one scale per plane for input `(B, M, K)`
and `dim=(1, 2)`. Reconstruction is `qdata * block_scale * supplied_scale`;
the same supplied scale can be used with [`scaled_mm()`](torch.nn.functional.scaled_mm.html#torch.nn.functional.scaled_mm).
The usual supplied scale is the maximum absolute value in the plane
divided by `6 * 448`. The supplied outer scale must be nonnegative
or NaN. The result is unspecified for nonfinite scales and for a
zero scale on a nonzero plane.
MXFP formats require `None`. Default: `None`.

Returns:

Quantized data and block scales. Batch axes

retain their positions in both outputs. For FP4 (MXFP4 and NVFP4),
each qdata element packs two values along `dim[1]`, first value
in the low nibble, halving that axis. For input `(M, K)` and
`dim=(0, 1)`, packed qdata has shape `(M, K // 2)` and strides
`(K // 2, 1)`. With `dim=(1, 0)`, it has shape `(M // 2, K)`
and strides `(1, M // 2)`.

In the selected axis order `(outer, inner)`, MXFP scales have
dtype `torch.float8_e8m0fnu` and compact shape
`(outer, inner // 32)`. NVFP4 scales have dtype
`torch.float8_e4m3fn` and compact shape `(outer, inner // 16)`.
With `SwizzleType.SWIZZLE_32_4_4`, both use shape `(1, L)`.
For MXFP, `L = 512 * ceil(outer / 128) * ceil(inner / 128)`.
For NVFP4, `L = 512 * ceil(outer / 128) * ceil(inner / 64)`.

Return type:

[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), [Tensor](../tensors.html#torch.Tensor)]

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
>>> # mxfp8 dim-k with swizzled scales
>>> qdata_k, scale_k = F.quantize_tensor(x, dim=(-2, -1), **mxfp8_kwargs)
>>> # mxfp8 dim-m on the same tensor
>>> qdata_m, scale_m = F.quantize_tensor(x, dim=(-1, -2), **mxfp8_kwargs)
>>> # mxfp8 dim-k with scales shared over 32x32 blocks
>>> qdata_square, scale_square = F.quantize_tensor(
... x, dim=(-2, -1), **mxfp8_kwargs, scaling_type_use_square_block_size=True
... )
>>> # mxfp8 dim-k with unswizzled scales
>>> plain_kwargs = {**mxfp8_kwargs, "swizzle_type": F.SwizzleType.NO_SWIZZLE}
>>> qdata_plain, scale_plain = F.quantize_tensor(x, dim=(-2, -1), **plain_kwargs)
>>> # mxfp4 uses the same scale configuration and packs two values per element
>>> mxfp4_kwargs = dict(
... scaling_type=F.ScalingType.BlockWise1x32,
... qdata_dtype=torch.float4_e2m1fn_x2,
... scaling_algorithm=F.ScalingAlgorithm.MXFP_E8M0_RU,
... swizzle_type=F.SwizzleType.SWIZZLE_32_4_4,
... )
>>> qdata_fp4, scale_fp4 = F.quantize_tensor(x, dim=(-2, -1), **mxfp4_kwargs)
>>> outer_scale = x.float().abs().amax(dim=(-2, -1), keepdim=True) / (6 * 448)
>>> nvfp4_kwargs = dict(
... scaling_type=F.ScalingType.BlockWise1x16,
... qdata_dtype=torch.float4_e2m1fn_x2,
... scaling_algorithm=F.ScalingAlgorithm.NVFP4_E4M3_RN,
... swizzle_type=F.SwizzleType.SWIZZLE_32_4_4,
... precalculated_scale=[outer_scale],
... )
>>> qdata_fp4, scale_fp4 = F.quantize_tensor(x, dim=(-2, -1), **nvfp4_kwargs)
```