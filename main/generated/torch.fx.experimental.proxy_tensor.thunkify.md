# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/fx/experimental/proxy_tensor.py#L918)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]