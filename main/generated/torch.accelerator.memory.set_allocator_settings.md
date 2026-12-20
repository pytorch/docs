# torch.accelerator.memory.set_allocator_settings

torch.accelerator.memory.set_allocator_settings(*settings*, */*)[[source]](https://github.com/pytorch/pytorch/blob/1069c6a803ceca957febd4008595fb3cd44ce6c3/torch/accelerator/memory.py#L51)

Set the given caching allocator options and leave the others unchanged.

Every value is checked before any option changes. Unlike
`PYTORCH_ALLOC_CONF` strings, values are typed: a bool, an int, a float,
a str, `None`, or a dict of those. As in a config string, a larger
`large_segment_size_mb` also raises `max_non_split_rounding_mb` unless
it is given. The options apply to the whole process, and an allocation in
another thread during the call can see some options changed and others not
yet. Memory snapshots keep reporting the last config string.

Parameters:

**settings** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict)) - options with the names and value types that
[`get_allocator_settings()`](torch.accelerator.memory.get_allocator_settings.html#torch.accelerator.memory.get_allocator_settings) returns. `roundup_power2_divisions`
also takes one int for every size. Its dict replaces the whole
table: the sizes up to the smallest key get that key's count, and
the sizes between or above the keys get 0 (no rounding) unless a
`">"` key gives the count above the largest one. Reserves are
fractions of device memory or strings such as `"40G"` for GiB.

Raises:

- [**TypeError**](https://docs.python.org/3/builtins/exceptions.html#TypeError) - if a value has the wrong type, such as a float for a size.
- [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) - if an option is unknown or a value is out of range, such
 as a negative size.

Note

Existing memory is not reallocated. On CUDA,
`per_process_memory_fraction` sets a device's memory limit when its
allocator is created; after that, only an allocator with
`throw_on_cudamalloc_oom` checks the new value, when it needs a new
segment. Use [`torch.cuda.memory.set_per_process_memory_fraction()`](torch.cuda.memory.set_per_process_memory_fraction.html#torch.cuda.memory.set_per_process_memory_fraction)
to change the limit of a device in use.