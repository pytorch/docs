# device

*class*torch.mtia.device(*device*)[[source]](https://github.com/pytorch/pytorch/blob/709c9372c946fb26203f0b9e0484ec1a2ce7b6c5/torch/mtia/__init__.py#L296)

Context-manager that changes the selected device.

Parameters:

**device** ([*torch.device*](../tensor_attributes.html#torch.device)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)) - device index to select. It's a no-op if
this argument is a negative integer or `None`.