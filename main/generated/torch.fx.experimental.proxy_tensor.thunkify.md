# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/c792f82ce5588d9711eff7a29e785bdeec23976e/torch/fx/experimental/proxy_tensor.py#L918)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]