# torch.xpu.memory.caching_allocator_delete

torch.xpu.memory.caching_allocator_delete(*mem_ptr*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/xpu/memory.py#L79)

Delete memory allocated using the XPU memory allocator.

Memory allocated with `caching_allocator_alloc()`
is freed here. The associated device and stream are tracked inside
the allocator.

Parameters:

**mem_ptr** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - memory address to be freed by the allocator.