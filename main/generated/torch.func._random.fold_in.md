# torch.func._random.fold_in

torch.func._random.fold_in(*key*, *data*)[[source]](https://github.com/pytorch/pytorch/blob/79f8393d62864712919865e5fe9656411f57b0f2/torch/func/_random.py#L119)

Deterministically derive a new key by folding in an integer value.

`data` may be a Python `int` or a single-item `uint64` or `int64`
tensor on the same device as `key`. Note that passing `data` as a
tensor prevents it from being baked into a captured CUDA graph, so the graph
can be replayed with a different value without recapture.

Equivalent to `split(key, data + 1)[data]`, but more efficient when
only a single derived key is needed. Useful for associating a key with
a loop iteration, layer index, or other integer identifier.

Supports batched keys: if `key` has shape `(*batch, K)`, `data` is
folded into each key independently.

Parameters:

- **key** ([*Tensor*](../tensors.html#torch.Tensor)) - A PRNG key returned by [`key()`](torch.func._random.key.html#torch.func._random.key), [`split()`](torch.func._random.split.html#torch.func._random.split), or
`fold_in()`.
- **data** ([*int*](https://docs.python.org/3/builtins/functions.html#int)*or*[*Tensor*](../tensors.html#torch.Tensor)) - The value to fold in, within
`[-2**63, 2**64 - 1]`. A value gives the same key whether passed
as an `int`, `uint64`, or `int64`; negative values are
treated as `2**64 + data`.

Returns:

A new key tensor with the same shape as `key`.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

Example:

```
>>> key = torch.func._random.key(42, device="cuda") 
>>> k0 = torch.func._random.fold_in(key, 0) 
>>> k1 = torch.func._random.fold_in(key, 1) 
>>> # Equivalent to split:
>>> keys = torch.func._random.split(key, 2) 
>>> assert torch.equal(k0, keys[0]) 
>>> assert torch.equal(k1, keys[1])
```