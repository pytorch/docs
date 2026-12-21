# AOTInductor: Ahead-Of-Time Compilation for Torch.Export-ed Models

AOTInductor is a specialized version of
[TorchInductor](https://dev-discuss.pytorch.org/t/torchinductor-a-pytorch-native-compiler-with-define-by-run-ir-and-symbolic-shapes/747),
designed to process exported PyTorch models, optimize them, and produce shared libraries as well
as other relevant artifacts.
These compiled artifacts are specifically crafted for deployment in non-Python environments,
which are frequently employed for inference deployments on the server side.

In this tutorial, you will gain insight into the process of taking a PyTorch model, exporting it,
compiling it into an artifact, and conducting model predictions using C++.

## Model Compilation

To compile a model using AOTInductor, we first need to use
[`torch.export.export()`](export/api_reference.html#torch.export.export) to capture a given PyTorch model into a
computational graph. [torch.export](export.html#torch-export) provides soundness
guarantees and a strict specification on the IR captured, which AOTInductor
relies on.

We will then use `torch._inductor.aoti_compile_and_package()` to compile the
exported program using TorchInductor, and save the compiled artifacts into one
package. The package is in the format of a [PT2 Archive Spec](export/pt2_archive.html#export-pt2-archive).

Note

If you have a CUDA-enabled device on your machine and you installed PyTorch with CUDA support,
the following code will compile the model into a shared library for CUDA execution.
Otherwise, the compiled artifact will run on CPU. For better performance during CPU inference,
it is suggested to enable freezing by setting `export TORCHINDUCTOR_FREEZING=1`
before running the Python script below. The same behavior works in an environment with Intel®
GPU as well.

```
import os
import torch

class Model(torch.nn.Module):
 def __init__(self):
 super().__init__()
 self.fc1 = torch.nn.Linear(10, 16)
 self.relu = torch.nn.ReLU()
 self.fc2 = torch.nn.Linear(16, 1)
 self.sigmoid = torch.nn.Sigmoid()

 def forward(self, x):
 x = self.fc1(x)
 x = self.relu(x)
 x = self.fc2(x)
 x = self.sigmoid(x)
 return x

with torch.no_grad():
 device = "cuda" if torch.cuda.is_available() else "cpu"
 model = Model().to(device=device)
 example_inputs=(torch.randn(8, 10, device=device),)
 batch_dim = torch.export.Dim("batch", min=1, max=1024)
 # [Optional] Specify the first dimension of the input x as dynamic.
 exported = torch.export.export(model, example_inputs, dynamic_shapes={"x": {0: batch_dim}})
 # [Note] In this example we directly feed the exported module to aoti_compile_and_package.
 # Depending on your use case, e.g. if your training platform and inference platform
 # are different, you may choose to save the exported model using torch.export.save and
 # then load it back using torch.export.load on your inference platform to run AOT compilation.
 output_path = torch._inductor.aoti_compile_and_package(
 exported,
 # [Optional] Specify the generated shared library path. If not specified,
 # the generated artifact is stored in your system temp directory.
 package_path=os.path.join(os.getcwd(), "model.pt2"),
 # [Optional] Specify Inductor configs
 # This specific max_autotune option will turn on more extensive kernel autotuning for
 # better performance.
 inductor_configs={"max_autotune": True,},
 )
```

In this illustrative example, the `Dim` parameter is employed to designate the first dimension of
the input variable "x" as dynamic. Notably, the path and name of the compiled library remain unspecified,
resulting in the shared library being stored in a temporary directory.
To access this path from the C++ side, we save it to a file for later retrieval within the C++ code.

## Inference in Python

There are multiple ways to deploy the compiled artifact for inference, and one of that is using Python.
We have provided a convenient utility API in Python `torch._inductor.aoti_load_package()` for loading
and running the artifact, as shown in the following example:

```
import os
import torch

device = "cuda" if torch.cuda.is_available() else "cpu"
model = torch._inductor.aoti_load_package(os.path.join(os.getcwd(), "model.pt2"))
print(model(torch.randn(8, 10, device=device)))
```

The input at inference time should have the same size, dtype, and stride as the input at export time.

Note

On Windows CPU builds using native MSVC and its VCOMP OpenMP runtime,
AOTInductor retains the OpenMP runtime until process exit so worker threads cannot
race its unloading. Model DLLs can still unload after their runners are destroyed,
and output tensors can outlive the runners.

Recompile existing packages to include this behavior. It relies on the native
MSVC `omp.h` declarations and excludes Clang and LLVM OpenMP. Retaining the runtime
does not guarantee that its threads or handles are reclaimed after each model;
package extraction and temporary-file cleanup are separate concerns.

## Inference in C++

Next, we use the following example C++ file `inference.cpp` to load the compiled artifact,
enabling us to conduct model predictions directly within a C++ environment.

```
#include <iostream>
#include <vector>

#include <torch/torch.h>
#include <torch/csrc/inductor/aoti_package/model_package_loader.h>

int main() {
 c10::InferenceMode mode;

 torch::inductor::AOTIModelPackageLoader loader("model.pt2");
 // Assume running on CUDA
 std::vector<torch::Tensor> inputs = {torch::randn({8, 10}, at::kCUDA)};
 std::vector<torch::Tensor> outputs = loader.run(inputs);
 std::cout << "Result from the first inference:"<< std::endl;
 std::cout << outputs[0] << std::endl;

 // The second inference uses a different batch size and it works because we
 // specified that dimension as dynamic when compiling model.pt2.
 std::cout << "Result from the second inference:"<< std::endl;
 // Assume running on CUDA
 std::cout << loader.run({torch::randn({1, 10}, at::kCUDA)})[0] << std::endl;

 return 0;
}
```

For building the C++ file, you can make use of the provided `CMakeLists.txt` file, which
automates the process of invoking `python model.py` for AOT compilation of the model and compiling
`inference.cpp` into an executable binary named `aoti_example`.

```
cmake_minimum_required(VERSION 3.18 FATAL_ERROR)
project(aoti_example)

find_package(Torch REQUIRED)

add_executable(aoti_example inference.cpp model.pt2)

add_custom_command(
 OUTPUT model.pt2
 COMMAND python ${CMAKE_CURRENT_SOURCE_DIR}/model.py
 DEPENDS model.py
)

target_link_libraries(aoti_example "${TORCH_LIBRARIES}")
```

Provided the directory structure resembles the following, you can execute the subsequent commands
to construct the binary. It is essential to note that the `CMAKE_PREFIX_PATH` variable
is crucial for CMake to locate the LibTorch library, and it should be set to an absolute path.
Please be mindful that your path may vary from the one illustrated in this example.

```
aoti_example/
 CMakeLists.txt
 inference.cpp
 model.py
```

```
$ mkdir build
$ cd build
$ CMAKE_PREFIX_PATH=/path/to/python/install/site-packages/torch/share/cmake cmake ..
$ cmake --build . --config Release
```

After the `aoti_example` binary has been generated in the `build` directory, executing it will
display results akin to the following:

```
$ ./aoti_example
Result from the first inference:
0.4866
0.5184
0.4462
0.4611
0.4744
0.4811
0.4938
0.4193
[ CUDAFloatType{8,1} ]
Result from the second inference:
0.4883
0.4703
[ CUDAFloatType{2,1} ]
```

## Running as CUDA graphs

A CUDA model compiled with `aot_inductor.cudagraphs=True` can run as CUDA graphs
that the runtime captures lazily, while serving calls, and replays, which cuts
the host overhead of launching kernels. The compile fails if the model can't be
captured, e.g. because it runs ops on the CPU, syncs with the host, uses side
streams or control flow (`torch.cond`, `while_loop`), mutates its inputs, or
has data-dependent shapes. Models that use random numbers are
rejected too, for now (attention without dropout is fine), and so is ROCm,
where a capture can't yet run safely next to other GPU work in the process
([ROCm/rocm-systems#12677](https://github.com/ROCm/rocm-systems/issues/12677)).

```
package_path = torch._inductor.aoti_compile_and_package(
 torch.export.export(model, example_inputs),
 inductor_configs={"aot_inductor.cudagraphs": True},
)
compiled = torch._inductor.aoti_load_package(package_path)
out = compiled.run_with_lazy_cuda_graphs(*example_inputs)
```

In C++, `AOTIModelPackageLoader::run_with_lazy_cuda_graphs` takes the same
arguments as `run`. Calling the model as usual still runs it eagerly, and
doesn't count as a warm-up.

- On each model instance (see `num_runners`), a new input layout (shapes and
strides) runs eagerly on its first call, is captured on its next call and
replayed after that. Only a thread that has already finished an eager call of
that layout on that instance captures it, since some libraries set up per
thread; any thread replays.
- Each model instance keeps up to `AOTI_RUNTIME_CUDA_GRAPH_MAX_GRAPHS` graphs
(an environment variable read when the model is loaded, default 8; a bad
value makes every `run_with_lazy_cuda_graphs` call fail) in its own memory
pool; past that, new layouts run eagerly.
- Replayed outputs are copies: they don't alias the inputs, and views among
outputs come back as separate tensors. Eager calls return the model's own
outputs.
- As with `torch.cuda.graph`, a failed capture raises the error; existing
graphs keep replaying, and the layout is captured again on its next call.
Compiling with `aot_inductor.cudagraphs=True` rejects models that can't be
captured.
- Capturing needs PyTorch's native CUDA caching allocator: under
`PYTORCH_ALLOC_CONF=backend:cudaMallocAsync`, every capture fails, so
`run_with_lazy_cuda_graphs` raises after each layout's first call; call the
model as usual instead.
- Once a graph is captured, the model's active constants can't change, so
`load_constants` fails; in C++, the inactive buffer can still be updated, but
not swapped in. Load the model again to use new weights.
- Calls can't run inside an outer CUDA graph capture, or on a model loaded with
`run_single_threaded=True`.

## Troubleshooting

Below are some useful tools for debugging AOT Inductor.

Debugging Tools

- [torch._logging](../../logging.html)
- [AOTInductor Minifier](torch.compiler_aot_inductor_minifier.html)
- [AOTInductor Debugging Guide](torch.compiler_aot_inductor_debugging_guide.html)

To enable runtime checks on inputs, set the environment variable `AOTI_RUNTIME_CHECK_INPUTS` to 1. This will raise a `RuntimeError` if the inputs to the compiled model differ in size, data type, or strides from those used during export.

On ROCm, a compiled model copies its constants to the GPU through two pinned staging buffers (64 MiB each by default, set with `AOTI_COPY_STAGE_BUFFER_BYTES`) taken from PyTorch's pinned host memory cache. Without them, ROCm tries to pin the model library's read-only pages, which can make creating a model take tens of seconds on MI300X. Set the environment variable `AOTI_COPY_USE_PINNED_ASYNC` to 0 to turn this off, or to 1 to turn it on for CUDA. The default comes from the PyTorch version that compiled the package, because this code is built into the model's shared library.

## API Reference

torch._inductor.aoti_compile_and_package(*exported_program*, *_deprecated_unused_args=None*, *_deprecated_unused_kwargs=None*, ***, *package_path=None*, *inductor_configs=None*)[[source]](https://github.com/pytorch/pytorch/blob/2a659a6cec501cdbac221e14a8d551f2cd7b31b3/torch/_inductor/__init__.py#L64)

Compiles the exported program with AOTInductor, and packages it into a .pt2
artifact specified by the input package_path. To load the package, you can
call `torch._inductor.aoti_load_package(package_path)`.

An example usage is as follows:

```
ep = torch.export.export(M(), ...)
aoti_file = torch._inductor.aoti_compile_and_package(
 ep, package_path="my_package.pt2"
)
compiled_model = torch._inductor.aoti_load_package("my_package.pt2")
```

To compile and save multiple models into a single `.pt2` artifact, you can do
the following:

```
ep1 = torch.export.export(M1(), ...)
aoti_file1 = torch._inductor.aot_compile(
 ep1, ..., options={"aot_inductor.package": True}
)
ep2 = torch.export.export(M2(), ...)
aoti_file2 = torch._inductor.aot_compile(
 ep2, ..., options={"aot_inductor.package": True}
)

from torch._inductor.package import package_aoti, load_package

package_aoti("my_package.pt2", {"model1": aoti_file1, "model2": aoti_file2})

compiled_model1 = load_package("my_package.pt2", "model1")
compiled_model2 = load_package("my_package.pt2", "model2")
```

Parameters:

- **exported_program** ([*ExportedProgram*](export/api_reference.html#torch.export.ExportedProgram)) - An exported program created through a call from torch.export
- **package_path** (*FileLike**|**None*) - Optional specified path to the generated .pt2 artifact.
- **inductor_configs** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict)*[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str)*,**Any**]**|**None*) - Optional dictionary of configs to control inductor.

Returns:

Path to the generated artifact

Return type:

[str](https://docs.python.org/3/builtins/stdtypes.html#str)

torch._inductor.aoti_load_package(*path*, *run_single_threaded=False*, *device_index=-1*, ***, *num_runners=1*, *use_stream_affinity=False*)[[source]](https://github.com/pytorch/pytorch/blob/2a659a6cec501cdbac221e14a8d551f2cd7b31b3/torch/_inductor/__init__.py#L257)

Loads a model from a PT2 package or an extracted PT2 package directory.

If multiple models were packaged into the PT2, this will load the default
model. To load a specific model, you can directly call the load API

```
from torch._inductor.package import load_package

compiled_model1 = load_package("my_package.pt2", "model1")
compiled_model2 = load_package("my_package.pt2", "model2")
```

Parameters:

- **path** (*FileLike*) - Path to the .pt2 package or extracted package directory.
- **run_single_threaded** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - Whether the model should be run without
thread synchronization logic. This is useful to avoid conflicts
when capturing calls with torch.cuda.graph, and incompatible with
run_with_lazy_cuda_graphs.
- **device_index** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - The index of the device to which the PT2 package is
to be loaded. By default, device_index=-1 is used, which corresponds
to the device cuda when using CUDA. Passing device_index=1 would
load the package to cuda:1, for example.
- **num_runners** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) - Number of model instances available for concurrent
execution.
- **use_stream_affinity** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) - Whether each non-null device stream should
retain a stable model instance. Intended for controlled
multi-stream benchmarking; this may reduce host-side pipelining.

Return type:

AOTICompiledModel