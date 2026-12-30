# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/6a177fbd8995f9fe88ed2eafefd56fd8e444e8ea/torch/fx/experimental/proxy_tensor.py#L921)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]