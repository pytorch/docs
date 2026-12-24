# torch.xpu.utilization

torch.xpu.utilization(*device=None*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/xpu/__init__.py#L1258)

Return the GPU compute engine utilization as a percentage.

The value is computed by dividing the active-time delta by the time delta
between two engine-activity reads separated by a 100ms sampling interval.

Parameters:

**device** ([*torch.device*](../tensor_attributes.html#torch.device)*,*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)*,**optional*) - selected device. Uses the
current device, given by [`current_device()`](torch.xpu.current_device.html#torch.xpu.current_device),
if `None` (default).

Return type:

[float](https://docs.python.org/3/builtins/functions.html#float)

Note

This function blocks for approximately 100ms per call due to the
sampling interval required to compute an accurate utilization reading.

Note

This API may require elevated privileges (e.g. `sudo`) to access GPU utilization information.