# torch.xpu.init

torch.xpu.init()[[source]](https://github.com/pytorch/pytorch/blob/42170e08381a5741bf31e59209cbbce0fd3f737b/torch/xpu/__init__.py#L374)

Initialize PyTorch's XPU state.
This is a Python API about lazy initialization that avoids initializing
XPU until the first time it is accessed. Does nothing if the XPU state is
already initialized.