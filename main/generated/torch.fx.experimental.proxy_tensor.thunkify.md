# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/42170e08381a5741bf31e59209cbbce0fd3f737b/torch/fx/experimental/proxy_tensor.py#L909)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]