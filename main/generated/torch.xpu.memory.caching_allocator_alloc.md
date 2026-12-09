# torch.xpu.memory.caching_allocator_alloc

torch.xpu.memory.caching_allocator_alloc(*size*, *device=None*, *stream=None*)[[source]](https://github.com/pytorch/pytorch/blob/290ec7980ed40cc718c27bf8bfea5ef7fc17225e/torch/xpu/memory.py#L39)

Perform a memory allocation using the XPU memory allocator.

Memory is allocated for a given device and a stream, this
function is intended to be used for interoperability with other
frameworks. Allocated memory is released through
`caching_allocator_delete()`.

Parameters:

- **size** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - number of bytes to be allocated.
- **device** ([*torch.device*](../tensor_attributes.html#torch.device)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)*or*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*,**optional*) - selected device. It uses the current device,
given by [`current_device()`](torch.xpu.current_device.html#torch.xpu.current_device), if `device` is `None` (default).
- **stream** ([*torch.Stream*](torch.Stream.html#torch.Stream)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)*,**optional*) - selected XPU stream, or an `int` pointer to
an existing SYCL queue (`sycl::queue*`). A raw queue must outlive the allocation
and its cached memory, i.e. until after `caching_allocator_delete()` and
`empty_cache()`. It uses the current stream, given by [`current_stream()`](torch.xpu.current_stream.html#torch.xpu.current_stream),
if `stream` is `None` (default).

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)