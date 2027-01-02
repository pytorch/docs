# device

*class*torch.cuda.device(*device*)[[source]](https://github.com/pytorch/pytorch/blob/2732945ca229279061674d34b6baaa94db5c34c2/torch/cuda/__init__.py#L733)

Context-manager that changes the selected device.

Parameters:

**device** ([*torch.device*](../tensor_attributes.html#torch.device)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)) - device index to select. It's a no-op if
this argument is a negative integer or `None`.