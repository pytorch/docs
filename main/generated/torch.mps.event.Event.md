# Event

*class*torch.mps.event.Event(*enable_timing=False*)[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/mps/event.py#L13)

Wrapper around an MPS event.

MPS events can monitor device progress, measure elapsed time, and synchronize
MPS streams. With `enable_timing=True`, each `record()` inserts a small
GPU memory fill and synchronization barriers into the stream.

Parameters:

**enable_timing** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)*,**optional*) - indicates if the event should measure time
(default: `False`)

Return type:

Self

elapsed_time(*end_event*)[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/mps/event.py#L54)

Returns the elapsed time in milliseconds between this event and `end_event`.

If MPS cannot encode a timing marker, the event still supports
synchronization, but this method raises [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError).

Note

Recording timing events adds GPU work that can dominate short intervals.
After warming up, run the workload several times between two events and
divide the elapsed time by the iteration count. This estimates average
time per iteration, not isolated kernel latency.

Return type:

[float](https://docs.python.org/3/builtins/functions.html#float)

query()[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/mps/event.py#L44)

Returns True if all work currently captured by event has completed.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

record(*stream=None*)[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/mps/event.py#L28)

Records the event in a given stream.

Parameters:

**stream** ([*torch.mps.Stream*](torch.mps.Stream_class.html#torch.mps.Stream)*,*[*torch.Stream*](torch.Stream.html#torch.Stream)*,**optional*) - Uses `torch.mps.current_stream()` if no stream is specified.

synchronize()[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/mps/event.py#L48)

Waits until the completion of all work currently captured in this event.
This prevents the CPU thread from proceeding until the event completes.

wait(*stream=None*)[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/mps/event.py#L36)

Makes all future work submitted to the given stream wait for this event.

Parameters:

**stream** ([*torch.mps.Stream*](torch.mps.Stream_class.html#torch.mps.Stream)*,*[*torch.Stream*](torch.Stream.html#torch.Stream)*,**optional*) - Uses `torch.mps.current_stream()` if no stream is specified.