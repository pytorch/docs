# TrackedFake

*class*torch.fx.experimental.symbolic_shapes.TrackedFake(*fake*, *source*, *symbolic_context*)[[source]](https://github.com/pytorch/pytorch/blob/bd81eba9f6b90faa8cb87936237022e029ec2588/torch/fx/experimental/symbolic_shapes.py#L2431)

Tracks the sources of all fake tensors we wrap in Dynamo.
Used by shape guard computation.