# TrackedFake

*class*torch.fx.experimental.symbolic_shapes.TrackedFake(*fake*, *source*, *symbolic_context*)[[source]](https://github.com/pytorch/pytorch/blob/2732945ca229279061674d34b6baaa94db5c34c2/torch/fx/experimental/symbolic_shapes.py#L2496)

Tracks the sources of all fake tensors we wrap in Dynamo.
Used by shape guard computation.