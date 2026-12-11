# torch.utils.deterministic

torch.utils.deterministic.fill_uninitialized_memory

A [`bool`](https://docs.python.org/3/builtins/functions.html#bool) that, if True, causes uninitialized memory to be filled with
a known value when [`torch.use_deterministic_algorithms()`](../generated/torch.use_deterministic_algorithms.html#torch.use_deterministic_algorithms) is set to
`True`. Floating point and complex values are set to NaN, and integer
values are set to the maximum value. `torch.float4_e2m1fn_x2` and
`torch.float6_e2m3fn_x4` have no NaN, so every byte is set to `0xFF`,
which makes each value the most negative finite one.

Default: `True`

Filling uninitialized memory is detrimental to performance. So if your
program is valid and does not use uninitialized memory as the input to an
operation, then this setting can be turned off for better performance and
still be deterministic.

The following operations will fill uninitialized memory when this setting is
turned on:

> - [`torch.Tensor.resize_()`](../generated/torch.Tensor.resize_.html#torch.Tensor.resize_) when called with a tensor that is not
> quantized
> - [`torch.empty()`](../generated/torch.empty.html#torch.empty)
> - [`torch.empty_strided()`](../generated/torch.empty_strided.html#torch.empty_strided)
> - [`torch.empty_permuted()`](../generated/torch.empty_permuted.html#torch.empty_permuted)
> - [`torch.empty_like()`](../generated/torch.empty_like.html#torch.empty_like)