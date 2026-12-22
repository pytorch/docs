# device_of

*class*torch.cuda.device_of(*obj*)[[source]](https://github.com/pytorch/pytorch/blob/87eb9a2f79bd270bd16e132396cb123da7d8a513/torch/cuda/__init__.py#L753)

Context-manager that changes the current device to that of given object.

You can use both tensors and storages as arguments. If a given object is
not allocated on a GPU, this is a no-op.

Parameters:

**obj** ([*Tensor*](../tensors.html#torch.Tensor)*or*[*Storage*](../distributed/transport.html#torch.distributed._transport.Storage)) - object allocated on the selected device.