# torch.foreach.clamp_

torch.foreach.clamp_(*inputs: TensorList*, */*, ***, *min: [int](https://docs.python.org/3/builtins/functions.html#int) | [float](https://docs.python.org/3/builtins/functions.html#float) | [bool](https://docs.python.org/3/builtins/functions.html#bool) | [complex](https://docs.python.org/3/builtins/functions.html#complex) | [SymInt](../torch.html#torch.SymInt) | [SymFloat](../torch.html#torch.SymFloat) | [SymBool](../torch.html#torch.SymBool) | [None](https://docs.python.org/3/builtins/constants.html#None) = None*, *max: [int](https://docs.python.org/3/builtins/functions.html#int) | [float](https://docs.python.org/3/builtins/functions.html#float) | [bool](https://docs.python.org/3/builtins/functions.html#bool) | [complex](https://docs.python.org/3/builtins/functions.html#complex) | [SymInt](../torch.html#torch.SymInt) | [SymFloat](../torch.html#torch.SymFloat) | [SymBool](../torch.html#torch.SymBool) | [None](https://docs.python.org/3/builtins/constants.html#None) = None*) → [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[Tensor](../tensors.html#torch.Tensor), ...] | [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[Tensor](../tensors.html#torch.Tensor)][[source]](https://github.com/pytorch/pytorch/blob/42170e08381a5741bf31e59209cbbce0fd3f737b/torch/foreach/__init__.py#L1015)

Clamps all elements of every tensor in `inputs` into the range
[min,max][\text{min}, \text{max}][min,max] in-place.

This is semantically equivalent to applying [`torch.clamp()`](torch.clamp.html#torch.clamp) independently
at every list position. Mutates every tensor in `inputs` and returns the exact input container object.

Tensor-list arguments must be non-empty.
An accelerated multi-tensor implementation is used only when supported by the
inputs; otherwise the operation falls back to per-tensor execution.

At least one of `min` or `max` must not be `None`.

Parameters:

- **inputs** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list)*or*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*of*[*Tensor*](../tensors.html#torch.Tensor)) - tensors to clamp in-place.
- **min** (*Number**,**optional*) - lower-bound of the range to be clamped to.
Default: `None`.
- **max** (*Number**,**optional*) - upper-bound of the range to be clamped to.
Default: `None`.

Returns:

the exact input list or tuple.