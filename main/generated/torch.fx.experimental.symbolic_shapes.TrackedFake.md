# TrackedFake

*class*torch.fx.experimental.symbolic_shapes.TrackedFake(*fake*, *source*, *symbolic_context*)[[source]](https://github.com/pytorch/pytorch/blob/3dc0b476454026dd52220ae691c48ecb2557bd96/torch/fx/experimental/symbolic_shapes.py#L2496)

Tracks the sources of all fake tensors we wrap in Dynamo.
Used by shape guard computation.