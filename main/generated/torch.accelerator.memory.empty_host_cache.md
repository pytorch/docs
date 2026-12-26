# torch.accelerator.memory.empty_host_cache

torch.accelerator.memory.empty_host_cache()[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/accelerator/memory.py#L101)

Release all unoccupied cached host (pinned) memory currently held by the host caching
allocator so that it can be used by other applications.

Note

This function is a no-op if the memory allocator for the current
[accelerator](../torch.html#accelerators) has not been initialized.

Note

Memory cached by a private pool that is still alive, such as a
`torch.cuda.HostMemPool` or the pool of a captured graph, is kept.