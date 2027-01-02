# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/2732945ca229279061674d34b6baaa94db5c34c2/torch/fx/experimental/proxy_tensor.py#L927)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]