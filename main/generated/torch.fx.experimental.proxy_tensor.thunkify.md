# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/71e4e4f51f19858ece5de4e5046aff6c0fb35efe/torch/fx/experimental/proxy_tensor.py#L918)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]