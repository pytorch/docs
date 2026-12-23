# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/bd81eba9f6b90faa8cb87936237022e029ec2588/torch/fx/experimental/proxy_tensor.py#L914)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]