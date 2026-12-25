# Control Flow - Associative Scan

`torch.associative_scan` is a structured control flow operator that performs an inclusive scan with an
associative combine function. It can logically be seen as implemented as follows:

```
def associative_scan(
 combine_fn: Callable[[pytree.PyTree, pytree.PyTree], pytree.PyTree],
 xs: pytree.PyTree,
 dim: int,
 reverse: bool = False,
) -> pytree.PyTree:
 result = []
 carry = xs.select(dim, 0)
 result.append(carry)
 for i in range(1, xs.size(dim)):
 carry = combine_fn(carry, xs.select(dim, i))
 result.append(carry)
 return torch.stack(result, dim=dim)
```

Because `combine_fn` is required to be associative, the computation can be parallelized using a
tree-reduction algorithm rather than executed sequentially. This enables efficient GPU implementations
for operations like cumulative sums, products, or other associative accumulations.

Warning

`torch.associative_scan` is a prototype feature in PyTorch. You may run into miscompiles.
Read more about feature classification at: https://pytorch.org/blog/pytorch-feature-classification-changes/#prototype

## Examples

Below is an example that uses `associative_scan` to compute a cumulative sum:

```
import torch
from torch._higher_order_ops.associative_scan import associative_scan

def add(x: torch.Tensor, y: torch.Tensor):
 return x + y

xs = torch.arange(1, 5, dtype=torch.float32) # [1, 2, 3, 4]
cumsum = associative_scan(add, xs, dim=0, combine_mode="generic")
print(cumsum)
```

Here is an example computing a cumulative product:

```
def mul(x: torch.Tensor, y: torch.Tensor):
 return x * y

xs = torch.arange(1, 5, dtype=torch.float32) # [1, 2, 3, 4]
cumprod = associative_scan(mul, xs, dim=0, combine_mode="generic")
print(cumprod)
```

We can export the model with associative_scan for further transformations and deployment.
This example uses dynamic shapes to allow variable sequence length:

```
class AssociativeScanModule(torch.nn.Module):
 def forward(self, xs: torch.Tensor) -> torch.Tensor:
 def combine_fn(x, y):
 return x + y

 return associative_scan(combine_fn, xs, dim=0, combine_mode="pointwise")

mod = AssociativeScanModule()
inp = torch.randn(5, 3, device="cuda")
dim_seq = torch.export.Dim("seq", min=2)
ep = torch.export.export(mod, (inp,), dynamic_shapes={"xs": {0: dim_seq}})
print(ep)
```

```
ExportedProgram:
 class GraphModule(torch.nn.Module):
 def forward(self, xs: "f32[s83, 3]"):
 # File: /data/users/angelayi/pytorch2/foo.py:25 in forward, code: return associative_scan(combine_fn, xs, dim=0, combine_mode="pointwise")
 movedim: "f32[s83, 3]" = torch.ops.aten.movedim.int(xs, 0, 0); xs = None

 # File: <eval_with_key>.3:6 in forward, code: select_copy = torch.select_copy(l_leaves_xs_0_, 0, 0); select_copy = None
 select_copy: "f32[3]" = torch.ops.aten.select_copy.int(movedim, 0, 0); select_copy = None

 # File: <eval_with_key>.3:8 in forward, code: associative_scan = torch.ops.higher_order.associative_scan(associative_scan_combine_fn_0, [l_leaves_xs_0_], ()); associative_scan_combine_fn_0 = l_leaves_xs_0_ = None
 associative_scan_combine_graph_0 = self.associative_scan_combine_graph_0
 associative_scan = torch.ops.higher_order.associative_scan(associative_scan_combine_graph_0, [movedim], ()); associative_scan_combine_graph_0 = movedim = None
 getitem: "f32[s83, 3]" = associative_scan[0]; associative_scan = None

 # File: /data/users/angelayi/pytorch2/foo.py:25 in forward, code: return associative_scan(combine_fn, xs, dim=0, combine_mode="pointwise")
 movedim_1: "f32[s83, 3]" = torch.ops.aten.movedim.int(getitem, 0, 0); getitem = None
 return (movedim_1,)

 class associative_scan_combine_graph_0(torch.nn.Module):
 def forward(self, arg0_1: "f32[3]", arg1_1: "f32[3]"):
 # File: <eval_with_key>.4:5 in forward, code: add = child + child_1; child = child_1 = None
 add: "f32[3]" = torch.ops.aten.add.Tensor(arg0_1, arg1_1); arg0_1 = arg1_1 = None
 return [add]

Graph signature:
 # inputs
 xs: USER_INPUT

 # outputs
 movedim_1: USER_OUTPUT
```

Notice that `torch.associative_scan` is lowered to `torch.ops.higher_order.associative_scan`, and the
combine function becomes a sub-graph attribute of the top-level graph module.

## Restrictions

- `combine_fn` must be associative: `combine_fn(combine_fn(a, b), c) == combine_fn(a, combine_fn(b, c))`.
- `combine_fn` must not in-place mutate its inputs.
- `combine_fn` must not reference variables from an outer scope (closures are not supported).
- `combine_fn`'s output cannot alias any of the inputs.
- All `xs` leaves must have the same size along `dim`.
- When `dim` is negative, all `xs` leaves must have the same number of dimensions.

## API Reference

torch._higher_order_ops.associative_scan.associative_scan(*combine_fn*, *xs*, *dim*, *reverse=False*, *combine_mode='pointwise'*)[[source]](https://github.com/pytorch/pytorch/blob/ae3ed2f96d0b17840bcdc0be9809220d4a22e8f8/torch/_higher_order_ops/associative_scan.py#L153)

Performs an inclusive scan with an associative combine function.

Warning

`torch.associative_scan` is a prototype feature in PyTorch. You may run
into miscompiles.
Read more about feature classification at:
[https://pytorch.org/blog/pytorch-feature-classification-changes/#prototype](https://pytorch.org/blog/pytorch-feature-classification-changes/#prototype)

With `combine_mode="pointwise"`, efficient execution requires runtime code
generation via `torch.compile`, and codegen is only supported on backends
with scan support (currently CUDA and XPU). On other devices the operator
still runs eagerly via the generic fallback.

Parameters:

- **combine_fn** (*Callable*) - A binary callable with type `(Tensor, Tensor) -> Tensor`,
or if input is a pytree `(pytree, pytree) -> pytree`.
This function must be pure, satisfy the associative property and have no
side-effects. It may close over lifted arguments (e.g. freevars), which may
require gradients. Without gradients, under `torch.compile` with
`backend="inductor"` tensor freevars are rejected; only `int`/`SymInt`
lifted arguments are supported there.
- **xs** ([*torch.Tensor*](../tensors.html#torch.Tensor)) - The input tensor, or nested pytree of tensors. All leaves
must have the same size along `dim`.
- **dim** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - the dimension to scan over. When `dim` is negative, all leaves
must have the same number of dimensions.
- **reverse** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - A boolean stating if the scan should be reversed with respect to `dim`, default `False`.
- **combine_mode** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - A string indicating whether the `combine_fn` is `pointwise` or `generic`, default `pointwise`.
If `combine_mode=pointwise`, `combine_fn` must be pure and may only contain pointwise
operations; under `torch.compile` `xs` must be on a backend with scan codegen support
(CUDA or XPU), otherwise the generic fallback is used.
In all other cases `combine_mode=generic` should be used.
Note: `combine_mode=pointwise` is more efficient than `combine_mode=generic`.
If gradients are required, `combine_mode=pointwise` uses the generic
implementation as well.

Returns:

A pytree of the same structure and shape as `xs`. If the scan dimension has size 0,
the output mirrors the (empty) input unchanged. The gradient with respect to `xs`
is also empty (size 0 along `dim`), since there are no elements to differentiate through.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

Example:

```
def add(x: torch.Tensor, y: torch.Tensor):
 return x + y

cumsum = associative_scan(add, x, dim)
```