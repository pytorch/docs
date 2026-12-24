# torch.accelerator.memory.get_allocator_settings

torch.accelerator.memory.get_allocator_settings()[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/accelerator/memory.py#L27)

Return the caching allocator options in effect, including defaults.

Keys are the option names of `PYTORCH_ALLOC_CONF` (see
[Optimizing memory usage with PYTORCH_ALLOC_CONF](../notes/cuda.html#cuda-memory-envvars)), and sizes with an `_mb` suffix are in MiB,
as there. `None` is an unlimited size or an unset
`expandable_segments_reserve`. `roundup_power2_divisions` maps
power-of-2 sizes in MiB to division counts. The options of the CUDA (also
ROCm) or MPS allocator are included in builds with that allocator, whether
or not a device is available; other builds return only the shared options.
`backend` is not included, as it cannot change at runtime.

The result can be passed to [`set_allocator_settings()`](torch.accelerator.memory.set_allocator_settings.html#torch.accelerator.memory.set_allocator_settings) to restore the
options. Neither function initializes the accelerator.

Example:

```
>>> saved = torch.accelerator.get_allocator_settings()
>>> torch.accelerator.set_allocator_settings({"max_split_size_mb": 128})
>>> torch.accelerator.set_allocator_settings(saved)
```

Return type:

[dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [*Any*](https://docs.python.org/3/library/typing.html#typing.Any)]