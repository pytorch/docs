# device

*class*torch.mps.device(*device*)[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/__init__.py#L38)

Context manager that selects the MPS device.

MPS supports only device 0, so this validates the device without switching it.
A negative integer or `None` is a no-op.