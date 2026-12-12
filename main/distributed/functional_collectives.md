# Functional Collectives

Functional collectives return new tensors instead of mutating their inputs and
are traceable by `torch.compile`. In eager mode the result is an
`AsyncCollectiveTensor` which waits on the collective on first use.

Functional collectives take the group as an argument. Under `torch.compile` they are traced into the graph so the compiler can reorder and overlap communication.

```
import torch.distributed as dist
import torch.distributed.functional_collectives as funcol

# group can be a ProcessGroup, DeviceMesh, (DeviceMesh, dim) or group name.
out = funcol.all_reduce(tensor, "sum", group=dist.group.WORLD)
gathered = funcol.all_gather_single(tensor, gather_dim=0, group=mesh)
```

torch.distributed.functional_collectives.all_reduce(*self*, *reduceOp*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L243)

Reduces the tensor data across all machines in such a way that all get
the final result.

The input tensor is left unmodified.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

:: N.B. `premul_sum` backward assumes the pre-multiplier is identical on
every rank. With a per-rank (or tensor) factor the backward is incorrect: it
re-applies `premul_sum` to the gradient, yielding `sum_s k_s * g_s`,
instead of scaling the summed gradient locally by this rank's `k_r`.

torch.distributed.functional_collectives.all_reduce_coalesced(*self*, *reduceOp*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L496)

Reduces a list of tensors across all machines in such a way that all get
the final result.

The all tensors in the input list are left unmodified.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

:: N.B. `premul_sum` backward assumes the pre-multiplier is identical on
every rank. With a per-rank (or tensor) factor the backward is incorrect: it
re-applies `premul_sum` to the gradient, yielding `sum_s k_s * g_s`,
instead of scaling the summed gradient locally by this rank's `k_r`.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[[*Tensor*](../tensors.html#torch.Tensor)]

torch.distributed.functional_collectives.all_gather_single(*self*, *gather_dim*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L283)

Gather tensor data across from all machines and concatenate over `gather_dim`.

The input tensor is left unmodified.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

torch.distributed.functional_collectives.all_gather_single_coalesced(*self*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L536)

Gather a list of tensors across from all machines.

Note that it currently only supports gather_dim = 0.

The input tensor is left unmodified.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[[*Tensor*](../tensors.html#torch.Tensor)]

torch.distributed.functional_collectives.reduce_scatter_single(*self*, *reduceOp*, *scatter_dim*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L351)

Reduces the tensor data across all machines in such a way that all get
the final result, then scatter the results to corresponding ranks.

The input tensor is left unmodified.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

torch.distributed.functional_collectives.reduce_scatter_single_coalesced(*inputs*, *reduceOp*, *scatter_dim*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L567)

Reduces a list of tensors across all machines in such a way that all get
the final result, then scatter the results to corresponding ranks.

The input tensors are left unmodified.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[[*Tensor*](../tensors.html#torch.Tensor)]

torch.distributed.functional_collectives.all_to_all_single(*self*, *output_split_sizes*, *input_split_sizes*, *group*, *tag=''*, ***, *config=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L670)

Each process splits input tensor and then scatters the split list
to all processes in a group. Then concatenate the received tensors from all
the processes in the group and return single output tensor.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

:: N.B. If you pass a PG or a 1D list to perform a MPMD collective, the compiler won't be able to recover
that information and perform collective algebraic optimization. Use other forms of input for that.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

torch.distributed.functional_collectives.broadcast(*self*, *src*, *group*, *tag=''*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L154)

Broadcasts the tensor to all processes in the given process group.

Parameters:

- **src** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Source rank
- **group** ([*ProcessGroup*](../distributed.html#torch.distributed.ProcessGroup)*or**List**[*[*int*](https://docs.python.org/3/builtins/functions.html#int)*]*) - The process group to work on.
- **tag** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*,**optional*) - A unique identifier for the collective. Default: empty string

torch.distributed.functional_collectives.reduce(*tensor*, */*, *dst*, *reduceOp*, *group*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L170)

Reduces the tensor data across all processes onto `dst`.

Returns zeros on ranks other than `dst`.

Backward is a collective: every rank must run backward through the output.

Parameters:

- **tensor** ([*Tensor*](../tensors.html#torch.Tensor)) - Input tensor.
- **dst** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Destination rank within the group (group-local rank).
- **reduceOp** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*or*[*ReduceOp*](../distributed.html#torch.distributed.ReduceOp)) - The reduction operation.
- **group** ([*ProcessGroup*](../distributed.html#torch.distributed.ProcessGroup)*,*[*DeviceMesh*](../distributed.html#torch.distributed.device_mesh.DeviceMesh)*,*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*DeviceMesh*](../distributed.html#torch.distributed.device_mesh.DeviceMesh)*,*[*int*](https://docs.python.org/3/builtins/functions.html#int)*]**, or*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - The process
group to work on: a `ProcessGroup`, 1D `DeviceMesh`,
`(DeviceMesh, dim)`, or group name.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

torch.distributed.functional_collectives.gather_single(*tensor*, */*, *dst*, *group*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L200)

Gathers tensors from all processes onto `dst`, concatenated along dim 0.

Every rank returns a tensor of the gathered shape; it is zeros on ranks other than `dst`.

Backward is a collective: every rank must run backward through the output.

Parameters:

- **tensor** ([*Tensor*](../tensors.html#torch.Tensor)) - Input tensor.
- **dst** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Destination rank within the group (group-local rank).
- **group** ([*ProcessGroup*](../distributed.html#torch.distributed.ProcessGroup)*,*[*DeviceMesh*](../distributed.html#torch.distributed.device_mesh.DeviceMesh)*,*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*DeviceMesh*](../distributed.html#torch.distributed.device_mesh.DeviceMesh)*,*[*int*](https://docs.python.org/3/builtins/functions.html#int)*]**, or*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - The process
group to work on: a `ProcessGroup`, 1D `DeviceMesh`,
`(DeviceMesh, dim)`, or group name.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

torch.distributed.functional_collectives.scatter_single(*tensor*, */*, *src*, *group*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L220)

Splits the tensor on `src` along dim 0 and sends one chunk to each process.

Every rank must pass a tensor of the same shape, whose dim 0 is divisible by the
group size; its data is ignored on ranks other than `src`.

Backward is a collective: every rank must run backward through the output.

Parameters:

- **tensor** ([*Tensor*](../tensors.html#torch.Tensor)) - Input tensor to scatter on `src`.
- **src** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Source rank within the group (group-local rank).
- **group** ([*ProcessGroup*](../distributed.html#torch.distributed.ProcessGroup)*,*[*DeviceMesh*](../distributed.html#torch.distributed.device_mesh.DeviceMesh)*,*[*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple)*[*[*DeviceMesh*](../distributed.html#torch.distributed.device_mesh.DeviceMesh)*,*[*int*](https://docs.python.org/3/builtins/functions.html#int)*]**, or*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) - The process
group to work on: a `ProcessGroup`, 1D `DeviceMesh`,
`(DeviceMesh, dim)`, or group name.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

torch.distributed.functional_collectives.permute_tensor(*self*, *src_dst*, *group*, *tag=''*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L1418)

Permutes the elements of the tensor according to the given source/destination pairs. src_dst should
be defined such that src_dst[m] == n means m sends to n.

Group can be one of:

List[int]: ranks participating in the collective.
List[List[int]]: 2D mesh of ranks taking part of this collective in MPMD.
ProcessGroup: Will perform a collective using the ranks and tag of the PG.
DeviceMesh: Do a SPMD collective over all ranks of the mesh
(DeviceMesh, int): Do a MPMD collective over one dimension of the DeviceMesh

Return type:

[*Tensor*](../tensors.html#torch.Tensor)

torch.distributed.functional_collectives.wait_tensor(*tensor*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L138)

Wait on a tensor returned by the collectives ops.

Waiting follows device semantics, which means blocking on CPU and synchronizing streams on CUDA.

torch.distributed.functional_collectives.wait_tensors(*tensors*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L147)

Wait on tensors returned by the same multi-output collective.

Return type:

[list](https://docs.python.org/3/builtins/stdtypes.html#list)[[*Tensor*](../tensors.html#torch.Tensor)]

*class*torch.distributed.functional_collectives.AsyncCollectiveTensor(*elem*)

A Tensor wrapper subclass that is used to trigger a call to wait
prior to first use of the underlying tensor.
Use it inside functional collective pytorch wrappers like the following:

```
def functional_collective(self, group, tag):
 group_name = _resolve_group(group, tag)
 tensor = torch.ops._c10d_functional.{collective}(self, ..., group_name)
 return _maybe_wrap_tensor(tensor)
```

numpy()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L1565)

Wait on the collective and return the result as a NumPy array.

tolist()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L1485)

Wait on the collective and return the result as a list.

trigger_wait()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L1509)

Wait on the collective if not yet completed and return the result tensor.

wait()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/distributed/_functional_collectives.py#L1518)

Wait on the collective and return the result tensor.

Return type:

[*Tensor*](../tensors.html#torch.Tensor)