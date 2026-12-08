# TrackedFake

*class*torch.fx.experimental.symbolic_shapes.TrackedFake(*fake*, *source*, *symbolic_context*)[[source]](https://github.com/pytorch/pytorch/blob/2f14b607577e58cdde59ea58124dff0180739331/torch/fx/experimental/symbolic_shapes.py#L2431)

Tracks the sources of all fake tensors we wrap in Dynamo.
Used by shape guard computation.