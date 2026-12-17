# torch.fx.experimental.optimization.reset_modules

torch.fx.experimental.optimization.reset_modules(*nodes*, *modules*, *old_modules*)[[source]](https://github.com/pytorch/pytorch/blob/de54147e8d585ae4345cb85a785d57d1a26f8380/torch/fx/experimental/optimization.py#L213)

Maps each module that's been changed with modules_to_mkldnn back to its
original.