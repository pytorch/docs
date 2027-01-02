# device

*class*torch.mps.device(*device*)[[source]](https://github.com/pytorch/pytorch/blob/2732945ca229279061674d34b6baaa94db5c34c2/torch/mps/__init__.py#L38)

Context manager that selects the MPS device.

MPS supports only device 0, so this validates the device without switching it.
A negative integer or `None` is a no-op.