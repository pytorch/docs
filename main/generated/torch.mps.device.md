# device

*class*torch.mps.device(*device*)[[source]](https://github.com/pytorch/pytorch/blob/6a177fbd8995f9fe88ed2eafefd56fd8e444e8ea/torch/mps/__init__.py#L38)

Context manager that selects the MPS device.

MPS supports only device 0, so this validates the device without switching it.
A negative integer or `None` is a no-op.