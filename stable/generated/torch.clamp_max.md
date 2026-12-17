# torch.clamp_max

torch.clamp_max(*input*, *max*, ***, *out=None*) → [Tensor](../tensors.html#torch.Tensor)

Clamps each element of `input` to be at most [`max`](torch.max.html#torch.max).
Equivalent to [`torch.clamp()`](torch.clamp.html#torch.clamp) with only [`max`](torch.max.html#torch.max) specified.
If [`max`](torch.max.html#torch.max) is a tensor, `input` and [`max`](torch.max.html#torch.max) are
broadcast to a common shape.

Parameters:

- **input** ([*Tensor*](../tensors.html#torch.Tensor)) - the input tensor.
- **max** (*Number**or*[*Tensor*](../tensors.html#torch.Tensor)) - upper bound for each element.

Keyword Arguments:

**out** ([*Tensor*](../tensors.html#torch.Tensor)*,**optional*) - the output tensor.

Examples:

```
>>> a = torch.tensor([-1.0, 0.5, 2.0])
>>> torch.clamp_max(a, 1.0)
tensor([-1.0000, 0.5000, 1.0000])
>>> torch.clamp_max(a, torch.tensor([[0.0], [1.0]]))
tensor([[-1.0000, 0.0000, 0.0000],
 [-1.0000, 0.5000, 1.0000]])
```