# torch.fx.experimental.optimization.reset_modules

torch.fx.experimental.optimization.reset_modules(*nodes*, *modules*, *old_modules*)[[source]](https://github.com/pytorch/pytorch/blob/ef1c5cc950ebeda883953c82ec768be5518db009/torch/fx/experimental/optimization.py#L213)

Maps each module that's been changed with modules_to_mkldnn back to its
original.