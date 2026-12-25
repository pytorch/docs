# torch.accelerator.memory.ipc_collect

torch.accelerator.memory.ipc_collect()[[source]](https://github.com/pytorch/pytorch/blob/ae3ed2f96d0b17840bcdc0be9809220d4a22e8f8/torch/accelerator/memory.py#L349)

Force collect [accelerator](../torch.html#accelerators) device memory released by IPC (Inter Process Communication).

Frees device memory of tensors previously shared with other processes once all consumers have released them,
and closes the shared memory file used for reference counting if it has no active counters. This is useful
when the producer process has stopped sending tensors and wants to release unused memory.

Note

This function is a no-op on the current [accelerator](../torch.html#accelerators) that do not support IPC.