# device

*class*torch.mps.device(*device*)[[source]](https://github.com/pytorch/pytorch/blob/71e4e4f51f19858ece5de4e5046aff6c0fb35efe/torch/mps/__init__.py#L38)

Context manager that selects the MPS device.

MPS supports only device 0, so this validates the device without switching it.
A negative integer or `None` is a no-op.