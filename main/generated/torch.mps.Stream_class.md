# Stream

*class*torch.mps.Stream(*device=None*, ***kwargs*)

Wrapper around an MPS stream.

An MPS stream is a linear sequence of execution that is independent from
other streams. Use the [`stream()`](torch.mps.stream_function.html#torch.mps.stream) context manager to ensure operators
run on the corresponding stream.

Parameters:

**device** ([*torch.device*](../tensor_attributes.html#torch.device)*or*[*int*](https://docs.python.org/3/builtins/functions.html#int)*,**optional*) - a device on which to allocate
the stream. If [`device`](torch.mps.device.html#torch.mps.device) is `None` (default) or a negative
integer, this will use the current device.

query()[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/streams.py#L84)

Check if all the work submitted has been completed.

Returns:

A boolean indicating if all kernels in this stream are completed.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

record_event(*event=None*)[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/streams.py#L65)

Record an event.

Parameters:

**event** (*torch.mps.Event**,*[*torch.Event*](torch.Event.html#torch.Event)*,**optional*) - event to record. If
not given, a new one will be allocated.

Returns:

Recorded event.

synchronize()[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/streams.py#L80)

Wait for all the kernels in this stream to complete.

wait_event(*event*)[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/streams.py#L40)

Make all future work submitted to the stream wait for an event.

Parameters:

**event** (*torch.mps.Event**,*[*torch.Event*](torch.Event.html#torch.Event)) - an event to wait for.

Note

This function returns without waiting for [`event`](../mps.html#module-torch.mps.event):. Only
future operations are affected.

wait_stream(*stream*)[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/mps/streams.py#L51)

Synchronize with another stream.

All future work submitted to this stream will wait until all kernels
submitted to a given stream at the time of call complete.

Parameters:

**stream** (*Stream**,*[*torch.Stream*](torch.Stream.html#torch.Stream)) - a stream to synchronize.

Note

This function returns without waiting for currently enqueued
kernels. Only future operations are affected.