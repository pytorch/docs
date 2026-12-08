# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/2f14b607577e58cdde59ea58124dff0180739331/torch/fx/experimental/proxy_tensor.py#L909)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]