# torch.Tensor.to

Tensor.to(**args*, ***kwargs*) → [Tensor](../tensors.html#torch.Tensor)

Performs Tensor dtype and/or device conversion. A [`torch.dtype`](../tensor_attributes.html#torch.dtype) and [`torch.device`](../tensor_attributes.html#torch.device) are
inferred from the arguments of `self.to(*args, **kwargs)`.

See [Device-to-host copies on NVLink-C2C systems](../notes/cuda.html#cuda-device-to-host-copies) for guidance on repeated CUDA-to-CPU
transfers and reusing CPU buffers.

Note

If the `self` Tensor already
has the correct [`torch.dtype`](../tensor_attributes.html#torch.dtype) and [`torch.device`](../tensor_attributes.html#torch.device), then `self` is returned.
Otherwise, the returned tensor is a copy of `self` with the desired
[`torch.dtype`](../tensor_attributes.html#torch.dtype) and [`torch.device`](../tensor_attributes.html#torch.device).

Note

If `self` requires gradients (`requires_grad=True`) but the target
`dtype` specified is an integer type, the returned tensor will implicitly
set `requires_grad=False`. This is because only tensors with
floating-point or complex dtypes can require gradients.

Here are the ways to call `to`:

to(*dtype*, *non_blocking=False*, *copy=False*, ***, *memory_format=torch.preserve_format*, *round=None*) → [Tensor](../tensors.html#torch.Tensor)

> Returns a Tensor with the specified [`dtype`](../tensor_attributes.html#torch.dtype)
> 
> 
> 
> Args:
> 
> memory_format ([`torch.memory_format`](../tensor_attributes.html#torch.memory_format), optional): the desired memory format of
> returned Tensor. Default: `torch.preserve_format`.
> 
> 
> 
> 
> round (str, optional): if given, the direction in which to round
> values that [`dtype`](../tensor_attributes.html#torch.dtype) cannot represent; see the note on
> [`round`](torch.round.html#torch.round) below.

Note

According to [C++ type conversion rules](https://en.cppreference.com/w/cpp/language/implicit_conversion.html),
converting floating point value to integer type will truncate the fractional part.
If the truncated value cannot fit into the target type (e.g., casting `torch.inf` to `torch.long`),
the behavior is undefined and the result may vary across platforms.

torch.to(*device=None*, *dtype=None*, *non_blocking=False*, *copy=False*, ***, *memory_format=torch.preserve_format*, *round=None*) → [Tensor](../tensors.html#torch.Tensor)

> Returns a Tensor with the specified [`device`](../tensor_attributes.html#torch.device) and (optional)
> [`dtype`](../tensor_attributes.html#torch.dtype). If [`dtype`](../tensor_attributes.html#torch.dtype) is `None` it is inferred to be `self.dtype`.
> When `non_blocking` is set to `True`, the function attempts to perform
> the conversion asynchronously with respect to the host, if possible. This
> asynchronous behavior applies to both pinned and pageable memory. However,
> caution is advised when using this feature. For more information, refer to the
> [tutorial on good usage of non_blocking and pin_memory](https://pytorch.org/tutorials/intermediate/pinmem_nonblock.html).
> When `copy` is set, a new Tensor is created even when the Tensor
> already matches the desired conversion.
> 
> 
> 
> Args:
> 
> memory_format ([`torch.memory_format`](../tensor_attributes.html#torch.memory_format), optional): the desired memory format of
> returned Tensor. Default: `torch.preserve_format`.
> 
> 
> 
> 
> round (str, optional): if given, the direction in which to round
> values that [`dtype`](../tensor_attributes.html#torch.dtype) cannot represent; see the note on
> [`round`](torch.round.html#torch.round) below.

torch.to(*other*, *non_blocking=False*, *copy=False*, ***, *memory_format=torch.preserve_format*, *round=None*) → [Tensor](../tensors.html#torch.Tensor)

> Returns a Tensor with same [`torch.dtype`](../tensor_attributes.html#torch.dtype) and [`torch.device`](../tensor_attributes.html#torch.device) as
> the Tensor `other`.
> When `non_blocking` is set to `True`, the function attempts to perform
> the conversion asynchronously with respect to the host, if possible. This
> asynchronous behavior applies to both pinned and pageable memory. However,
> caution is advised when using this feature. For more information, refer to the
> [tutorial on good usage of non_blocking and pin_memory](https://pytorch.org/tutorials/intermediate/pinmem_nonblock.html).
> When `copy` is set, a new Tensor is created even when the Tensor
> already matches the desired conversion.
> 
> 
> 
> Args:
> 
> memory_format ([`torch.memory_format`](../tensor_attributes.html#torch.memory_format), optional): the desired memory format of
> returned Tensor. Default: `torch.preserve_format`.
> 
> 
> 
> 
> round (str, optional): if given, the direction in which to round
> values that the dtype of `other` cannot represent; see the
> note on [`round`](torch.round.html#torch.round) below.

Note

When `non_blocking` is `True` and the conversion is issued on
a non-default CUDA stream, the caller is responsible for proper
cross-stream synchronization. See [CUDA streams](../notes/cuda.html#cuda-stream-semantics) for
the required pattern.

Note

[`round`](torch.round.html#torch.round) rounds the values that the dtype cannot represent, in an
IEEE 754 direction: `"to_nearest_even"` (as without [`round`](torch.round.html#torch.round)),
`"toward_zero"`, `"toward_positive"` or `"toward_negative"`. The exact
value is rounded once, also from `float64`. It needs a strided, non-nested
floating-point tensor and a dtype that cannot represent every value of the
tensor's dtype, runs on the CPU or a CUDA device (tensors on other devices
only while moving to or from one), and is only available in Python.

Values whose magnitude is rounded down saturate at the largest finite
value; other overflows give infinity or, for dtypes without infinity, what a
conversion without [`round`](torch.round.html#torch.round) gives (the largest finite value for
`torch.float8_e4m3fn` and `torch.float8_e5m3fnu`, NaN otherwise). The
unsigned `torch.float8_e8m0fnu` and `torch.float8_e5m3fnu` round the
magnitude, so `"toward_negative"` behaves like `"toward_zero"`;
`torch.float8_e8m0fnu` clamps below 2−1272^{-127}2−127 and rounds ties up.
Infinities and NaN convert as without [`round`](torch.round.html#torch.round), in every mode (NaN's
sign and payload may differ).

A device change is a separate transfer, blocking (even with
`non_blocking`) when the conversion then runs on the CPU, and the
result is never `self`. The gradient is the identity, as for a plain
conversion. On a DTensor with a `Partial` sum or average placement (or
max or min, when converting to a float8 dtype), the input is reduced before
it is rounded (a conversion without [`round`](torch.round.html#torch.round) keeps the placement).

Example:

```
>>> tensor = torch.randn(2, 2) # Initially dtype=float32, device=cpu
>>> tensor.to(torch.float64)
tensor([[-0.5044, 0.0005],
 [ 0.3310, -0.0584]], dtype=torch.float64)

>>> cuda0 = torch.device('cuda:0')
>>> tensor.to(cuda0)
tensor([[-0.5044, 0.0005],
 [ 0.3310, -0.0584]], device='cuda:0')

>>> tensor.to(cuda0, dtype=torch.float64)
tensor([[-0.5044, 0.0005],
 [ 0.3310, -0.0584]], dtype=torch.float64, device='cuda:0')

>>> other = torch.randn((), dtype=torch.float64, device=cuda0)
>>> tensor.to(other, non_blocking=True)
tensor([[-0.5044, 0.0005],
 [ 0.3310, -0.0584]], dtype=torch.float64, device='cuda:0')

>>> x = torch.tensor([0.1, -0.1])
>>> x.to(torch.bfloat16)
tensor([ 0.1001, -0.1001], dtype=torch.bfloat16)
>>> x.to(torch.bfloat16, round="toward_zero")
tensor([ 0.0996, -0.0996], dtype=torch.bfloat16)
```