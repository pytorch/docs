# torch.mps.is_initialized

torch.mps.is_initialized()[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/__init__.py#L29)

Return whether the MPS backend is initialized in this process.

MPS is initialized on import when built. Use [`is_available()`](torch.mps.is_available.html#torch.mps.is_available) to check
whether an MPS device is available.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)