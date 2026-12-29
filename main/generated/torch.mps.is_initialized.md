# torch.mps.is_initialized

torch.mps.is_initialized()[[source]](https://github.com/pytorch/pytorch/blob/2773c1ff5d45c5ea651ea9a439f900f8d928e4aa/torch/mps/__init__.py#L29)

Return whether the MPS backend is initialized in this process.

MPS is initialized on import when built. Use [`is_available()`](torch.mps.is_available.html#torch.mps.is_available) to check
whether an MPS device is available.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)