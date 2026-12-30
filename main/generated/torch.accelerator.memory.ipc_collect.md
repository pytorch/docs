# torch.accelerator.memory.ipc_collect

torch.accelerator.memory.ipc_collect()[[source]](https://github.com/pytorch/pytorch/blob/6a177fbd8995f9fe88ed2eafefd56fd8e444e8ea/torch/accelerator/memory.py#L349)

Force collect [accelerator](../torch.html#accelerators) device memory released by IPC (Inter Process Communication).

Frees device memory of tensors previously shared with other processes once all consumers have released them,
and closes the shared memory file used for reference counting if it has no active counters. This is useful
when the producer process has stopped sending tensors and wants to release unused memory.

Note

This function is a no-op on the current [accelerator](../torch.html#accelerators) that do not support IPC.