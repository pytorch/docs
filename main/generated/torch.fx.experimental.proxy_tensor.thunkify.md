# torch.fx.experimental.proxy_tensor.thunkify

torch.fx.experimental.proxy_tensor.thunkify(*tracer*, *f*, **args*, ***kwargs*)[[source]](https://github.com/pytorch/pytorch/blob/0418afa80d06ba2a9fe67f405a833bb584701958/torch/fx/experimental/proxy_tensor.py#L915)

Delays computation of f until it's called again
Also caches the result

Return type:

*Thunk*[*R*]