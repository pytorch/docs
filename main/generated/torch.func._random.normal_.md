# torch.func._random.normal_

torch.func._random.normal_(*key*, *result*, ***, *mean=0.0*, *std=1.0*)[[source]](https://github.com/pytorch/pytorch/blob/42170e08381a5741bf31e59209cbbce0fd3f737b/torch/func/_random.py#L168)

Fill `result` in-place with normal random values from a PRNG key.

The values are drawn from a normal distribution with the specified `mean`
and `std`. The output is fully determined by the key, so calling with the
same key always produces the same result.

Supports batched keys: if `key` has shape `(*batch, K)`, the leading
dimensions of `result` must be broadcastable with `*batch` and each key
independently generates its slice of the output.

Gradients flow to tensor `mean` / `std` as for a reparameterized sample
(like `torch.distributions.Distribution.rsample()`).

Parameters:

- **key** ([*Tensor*](../tensors.html#torch.Tensor)) - A PRNG key returned by [`key()`](torch.func._random.key.html#torch.func._random.key), [`split()`](torch.func._random.split.html#torch.func._random.split), or
[`fold_in()`](torch.func._random.fold_in.html#torch.func._random.fold_in).
- **result** ([*Tensor*](../tensors.html#torch.Tensor)) - The output tensor to fill in-place.
- **mean** ([*float*](https://docs.python.org/3/builtins/functions.html#float)*or*[*Tensor*](../tensors.html#torch.Tensor)) - Mean of the normal distribution. A
floating-point tensor must broadcast to `result` and gives a mean
per element. Default: `0.0`.
- **std** ([*float*](https://docs.python.org/3/builtins/functions.html#float)*or*[*Tensor*](../tensors.html#torch.Tensor)) - Standard deviation of the normal distribution.
A floating-point tensor must broadcast to `result` and gives a
standard deviation per element. Default: `1.0`.

Returns:

`result`, filled with normal random values.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

Example:

```
>>> key = torch.func._random.key(42, device="cuda") 
>>> result = torch.empty(1000, device="cuda") 
>>> torch.func._random.normal_(key, result)
```