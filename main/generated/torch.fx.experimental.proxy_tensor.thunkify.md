# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/1069c6a803ceca957febd4008595fb3cd44ce6c3/torch/fx/experimental/proxy_tensor.py#L914)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]