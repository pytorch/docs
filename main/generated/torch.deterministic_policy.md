# torch.deterministic_policy

torch.deterministic_policy(*debug_mode*)[[source]](https://github.com/pytorch/pytorch/blob/84b10a50790396eccb2a2b05d96c46fbcd57dd7d/torch/__init__.py#L2050)

Context manager that overrides the deterministic debug mode for the
current OS thread until the scope exits. Calls to
[`torch.use_deterministic_algorithms()`](torch.use_deterministic_algorithms.html#torch.use_deterministic_algorithms) change the process-wide default
without changing an active override. For temporary changes, use a nested
scope rather than saving [`torch.are_deterministic_algorithms_enabled()`](torch.are_deterministic_algorithms_enabled.html#torch.are_deterministic_algorithms_enabled) and
restoring it with the process-wide setter: the getter returns the effective
thread setting, not necessarily the process default.

In eager autograd, a backward op uses the stricter of its forward override
and the backward caller's effective mode: `"error"` takes precedence over
`"warn"`, which takes precedence over `"default"`. Ops recorded without
an override and leaf gradient accumulation (including post-accumulate-grad
hooks) use the caller's mode alone.

A backward graph compiled with deterministic algorithms disabled cannot run
with them enabled, even in warn-only mode. Compiled Autograd does not apply
per-node forward overrides.

`at::launch` tasks inherit the launching thread's override. New Python
threads and `at::parallel_for` workers do not inherit overrides.

Compiled functions guard on the resolved policy.

Parameters:

**debug_mode** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)) - `"default"`/0, `"warn"`/1 or `"error"`/2,
as in [`torch.set_deterministic_debug_mode()`](torch.set_deterministic_debug_mode.html#torch.set_deterministic_debug_mode).

Return type:

[*AbstractContextManager*](https://docs.python.org/3/library/contextlib.html#contextlib.AbstractContextManager)[None]

Example:

```
>>> with torch.deterministic_policy("error"):
... y = model(x)
```