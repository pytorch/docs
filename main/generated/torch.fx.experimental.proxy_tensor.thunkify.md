# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/2773c1ff5d45c5ea651ea9a439f900f8d928e4aa/torch/fx/experimental/proxy_tensor.py#L918)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]