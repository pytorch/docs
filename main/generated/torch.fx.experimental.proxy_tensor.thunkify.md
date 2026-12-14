# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/40ef11aa563fde4cf9c0839fd3b314391e2138d3/torch/fx/experimental/proxy_tensor.py#L914)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]