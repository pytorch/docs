# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/c2b6bb22339054e3f457a7480c667c33056614cc/torch/fx/experimental/proxy_tensor.py#L921)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]