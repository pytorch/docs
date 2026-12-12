# TrackedFake

*class*torch.fx.experimental.symbolic_shapes.TrackedFake(*fake*, *source*, *symbolic_context*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/fx/experimental/symbolic_shapes.py#L2431)

Tracks the sources of all fake tensors we wrap in Dynamo.
Used by shape guard computation.