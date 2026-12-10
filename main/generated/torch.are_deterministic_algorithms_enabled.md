# torch.are_deterministic_algorithms_enabled

torch.are_deterministic_algorithms_enabled()[[source]](https://github.com/pytorch/pytorch/blob/84b10a50790396eccb2a2b05d96c46fbcd57dd7d/torch/__init__.py#L1991)

Returns True if deterministic algorithms are enabled for the current
OS thread, using its override if present or the process-wide default
otherwise. Refer to [`torch.deterministic_policy()`](torch.deterministic_policy.html#torch.deterministic_policy) and
[`torch.use_deterministic_algorithms()`](torch.use_deterministic_algorithms.html#torch.use_deterministic_algorithms) for more details.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)