# TrackedFake

*class*torch.fx.experimental.symbolic_shapes.TrackedFake(*fake*, *source*, *symbolic_context*)[[source]](https://github.com/pytorch/pytorch/blob/c792f82ce5588d9711eff7a29e785bdeec23976e/torch/fx/experimental/symbolic_shapes.py#L2433)

Tracks the sources of all fake tensors we wrap in Dynamo.
Used by shape guard computation.