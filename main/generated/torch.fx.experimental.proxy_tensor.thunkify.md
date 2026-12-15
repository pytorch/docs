# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/a69db4fbc2427ad27d75768a2c988c223ac20550/torch/fx/experimental/proxy_tensor.py#L914)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]