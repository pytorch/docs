# TunableOp

## Overview

This module exposes a TunableOp interface.

Some operations, such as GEMMs, could be implemented using more than one library
or more than one technique. For example, a GEMM could be implemented for CUDA or
ROCm using either the blas or blasLt libraries. Further, ROCm's rocblas and
hipblaslt libraries allow the user to query for all possible algorithms and then
choose one. How does one know which implementation is the fastest and should be
chosen? That's what TunableOp provides.

### Enabling TunableOp and Tuning Separately

The TunableOp feature is enabled separately from enabling the tuning phase
itself. Enabling TunableOp means that PyTorch will replace any standard
operators with their Tunable implementations. Any call to a TunableOp first
checks whether it has already been tuned for the given operator inputs. If so,
it will immediately call the tuned operation; no further tuning will take place
even when the tuning setting is enabled. Instead if no tuning result is found,
and tuning is enabled, the TunableOp will benchmark every registered
implementation of that operator for the given set of inputs and select the
fastest.

### File Input and Output

The first time any TunableOp is invoked, the internal database of tuned
operations will be prepared by attempting to read the results from the given
file. The default filename is 'tunableop_results.csv'. To support tuning when
multiple GPUs are used across multiple processes, the GPU device ordinal is
automatically inserted into the filename to avoid multiple processes overwriting
the same file.

If tuning is enabled and new tunings are discovered during the course of your
workload, it will also write out to this same filename with all tunings, both
the ones it read in at startup as well as the new ones found at runtime. This
can be used, for example, to build up a tunings file across many workloads by
reusing the same file. The output file is automatically created when the
application terminates. This behavior can be controlled by the C++ and Python
APIs but not the environment variables.

Assuming you specified a filename, you'll end up with a CSV file with contents
like so:

```
Validator,PT_VERSION,2.2.0
Validator,ROCM_VERSION,6.0.0.0-12969-1544e39
Validator,HIPBLASLT_VERSION,0.6.0-a9c5cc7
Validator,ROCBLAS_VERSION,4.0.0-72e57364-dirty
GemmTunableOp_float_NT,nt_25088_4096_64,Gemm_Hipblaslt_1219,1.262
GemmTunableOp_float_NT,nt_4096_4096_64,Gemm_Rocblas_1216,0.033
```

Note the "Validator" lines. If you change a library version, or ROCm version, or
PyTorch version, TunableOp will detect this and reject the tunings file because
the prior tunings are likely affected by other software changes.

The remaining lines are the tuned solutions for each TunableOp encountered
during your execution. Each line consists of 4 comma-separated fields: operator
name, operator parameters, solution name, and average execution time. The
execution time is an optional field. The CSV file can be edited, but with
caution. For example, the solution name (field 3) can be changed to "Default"
and it will fall back to the original PyTorch untuned implementation. Or, in the
case of ROCm's hipBLAS or hipBLASLt libraries, if you know the specific solution
index you can override the solution that TunableOp selected by replacing the
value. The operator name and parameters (fields 1 and 2) are internally named
and should not be modified. In the case of GemmTunableOp, field 1 indicates the
datatype and whether the inputs are transposed (T) or not (N) and field 2
indicates the M, N, K input shapes.

There is an option to enable verbose output but it is only recommended for
debugging purposes. This will produce a lot of diagnostic messages but may be
useful to see if TunableOp is being used at all. Otherwise, TunableOp is
completely silent, besides file output, unless there is a warning or error
during its use. The verbose option is only available by setting the environment
variable PYTORCH_TUNABLEOP_VERBOSE=1.

### A Note on Tuning Behavior, Warmup, and Cache Effects

Tuning an operator consists of iterating through the list or registered
implementations and profiling each one. The profile is established by running a
single implementation in a loop multiple times and taking the average execution
time. There is also an optional warmup phase prior to tuning that can help with
reaching stable power states by the hardware. During tuning of a workload the
various hardware caches will more likely produce hits than when not tuning.
There are options for flushing the instruction cache and rotate the input tensors
which might help produce a more faithful profile of the tuned operator as if the
operator were run within a larger workload instead of in a tight, repetitive loop.

By default, each possible solution for a given operator will be run for either
100 iterations or as many iterations that can be run within 30ms, whichever is
smaller, and its average execution will be calculated. The fastest solution
among all that were successfully profiled will be chosen. A profile might fail
if the given solution doesn't achieve the same accuracy as the default
implementation or if the solution returns an error code.

CUDA cuBLASLt support uses the TunableOp result cache and profiling machinery
to time a configurable number of cuBLASLt heuristic candidates.

### Current Tunable Operators

#### TunableGemm for ROCm

Any call to at::cuda::blas::gemm() or ::bgemm() will be routed through TunableOp
when enabled. Calling gemm() for a given set of input arguments
(transa, transb, m, n, k) on ROCm will attempt to use the fastest available
implementation across both rocblas and hipblaslt. On CUDA, TunableGemm registers
cuBLASLt heuristic candidates for GEMM paths that already use cuBLASLt.

#### cuBLASLt Heuristic Tuning for CUDA

The number of cuBLASLt heuristic candidates is controlled by
set_cublaslt_requested_algo_count() or
PYTORCH_TUNABLEOP_CUBLASLT_REQUESTED_ALGO_COUNT, which defaults to 8. If this
count is 1, only the top cuBLASLt heuristic candidate is available.

A tuned cuBLASLt solution is only used if the current reduced-precision and
split-K reduction settings
(`torch.backends.cuda.matmul.allow_fp16_reduced_precision_reduction` and
`torch.backends.cuda.matmul.allow_bf16_reduced_precision_reduction`) allow
its reduction scheme. Otherwise TunableOp warns once and falls back to the
untuned implementation. To use tuned solutions under stricter settings, tune
under those settings.

### Offline Tuning

#### Motivation

There are several use cases for offline tuning.

One use case involves a workload with a high-memory utilization, where regular tuning might lead to running out of memory.

Another use case is for compute-intensive workloads. In such cases, it is more resource-efficient to collect
the GEMMs for the workload once and then tune repeatedly with different tuning parameters or libraries.

#### Workflow

There are basically two steps:
1) Set the environment variables to collect the untuned GEMM and this will generate `tunableop_untuned0.csv`:

```
export PYTORCH_TUNABLEOP_ENABLED=1
export PYTORCH_TUNABLEOP_TUNING=0
export PYTORCH_TUNABLEOP_RECORD_UNTUNED=1
...
```

1. Run a Python script that reads the `tunableop_untuned0.csv` and generates the `tunableop_results0.csv`, like this:

```
import torch.cuda.tunable as tunable
import os

os.putenv("PYTORCH_TUNABLEOP_ENABLED", "1")
os.putenv("PYTORCH_TUNABLEOP_TUNING", "1")
os.putenv("PYTORCH_TUNABLEOP_RECORD_UNTUNED", "0")
tunable.tune_gemm_in_file("tunableop_untuned0.csv")
```

It is also possible to take multiple untuned files and distribute the GEMMs for tuning to multiple GPUs
within a single node. In the first step, the GEMMs are first gathered and duplicate GEMMs are eliminated.
Next, the GEMMs are distributed to different GPUs for tuning. After all GEMMs are tuned, the results from
all the GPUs are then gathered into a single file whose base filename has `_full0` appended to it
(for example `tunableop_results_full0.csv`). Finally, this new file, containing the gathered results, will be
duplicated N times, once for each GPU as convenience to the user will run the workload with the tuned
configuration on N GPUs.

```
if __name__ == "__main__":
 num_gpus = 8 # number of GPUs that will be used during the tuning process
 tunable.mgpu_tune_gemm_in_file("tunableop_untuned?.csv", num_gpus)
```

Note that the usage of the `mgpu_tune_gemm_in_file` API is different from its single GPU counterpart
(`tune_gemm_in_file`). The body of the Python script that calls the API must be wrapped in `main()` as shown
due to the use of concurrent futures module. The argument to `mgpu_tune_gemm_in_file` must contain a wild card
expression (`?` or `*`) to generate the list of untuned files containing the GEMMs to be processed. The `num_gpus`
must between 1 and the total number of GPUs available.

### Tuning Context

The behavior of TunableOp is currently manipulated through environment
variables, the C++ interface of at::cuda::tunable::getTuningContext(), or the
torch.cuda.tunable python interfaces. The environment variables take precedence
over any setting you manipulate using the C++ or Python APIs. In a process that
uses managed TunableOp (see `is_managed()`), the settings that enable
TunableOp, tuning, recording or a results file no longer apply: each call's
binding decides whether TunableOp results are used.

#### Environment Variable Interface

Environment variables are cached the first time they are read. You cannot use the
environment variable interface programmatically since the settings become fixed.
Use the C++ or Python APIs instead.

## API Reference

torch.cuda.tunable.enable(*val=True*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L251)

This is the big on/off switch for all TunableOp implementations.

torch.cuda.tunable.is_enabled()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L256)

Returns whether the TunableOp feature is enabled.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

torch.cuda.tunable.is_managed()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L261)

Returns whether this process uses managed TunableOp.

Warning

Managed mode is experimental and may change without notice.

Managed mode is turned on from C++ by a serving process with
`at::InitializeManagedTunableOp()` and cannot be turned off. Once it is
on, each call's binding decides whether TunableOp results are used, and
`is_enabled()` reports the current thread's binding. The setters that
enable TunableOp, tuning, recording, wildcard fallback or a results file,
and the `PYTORCH_TUNABLEOP_*` environment variables with the same
effect, no longer apply to any call. `read_file()` still loads rows
into the process-wide table, which managed calls never read. Logging and
the variables that select rocBLAS or hipBLASLt candidates still apply.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

torch.cuda.tunable.tuning_enable(*val=True*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L280)

Enable tuning of TunableOp implementations.

When enabled, if a tuned entry isn't found, run the tuning step and record
the entry.

torch.cuda.tunable.tuning_is_enabled()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L289)

Returns whether TunableOp implementations can be tuned.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

torch.cuda.tunable.record_untuned_enable(*val=True*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L294)

Enable recording untuned TunableOp operations for offline tuning.

When enabled, if a tuned entry isn't found, write it to the untuned file.

torch.cuda.tunable.record_untuned_is_enabled()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L302)

Returns whether TunableOp operations are recorded for offline tuning.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

torch.cuda.tunable.set_max_tuning_duration(*duration*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L379)

Set max time in milliseconds to spend tuning a given solution.

If both max tuning duration and iterations are set, the smaller of the two
will be honored. At minimum 1 tuning iteration will always be run.

torch.cuda.tunable.get_max_tuning_duration()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L388)

Get max time to spend tuning a given solution.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

torch.cuda.tunable.set_max_tuning_iterations(*iterations*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L393)

Set max number of iterations to spend tuning a given solution.

If both max tuning duration and iterations are set, the smaller of the two
will be honored. At minimum 1 tuning iteration will always be run.

torch.cuda.tunable.get_max_tuning_iterations()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L402)

Get max iterations to spend tuning a given solution.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

torch.cuda.tunable.set_cublaslt_requested_algo_count(*count*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L407)

Set the number of cuBLASLt heuristic algorithms to request on CUDA.

Values less than 1 are clamped to 1.

torch.cuda.tunable.get_cublaslt_requested_algo_count()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L415)

Get the number of cuBLASLt heuristic algorithms requested on CUDA.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

torch.cuda.tunable.set_filename(*filename*, *insert_device_ordinal=False*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L492)

Set the filename to use for input/output of tuning results.

If `insert_device_ordinal` is `True` then the current device ordinal
will be added to the given filename automatically. This can be used in a
1-process-per-gpu scenario to ensure all processes write to a separate file.

torch.cuda.tunable.get_filename()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L502)

Get the results filename.

Return type:

[str](https://docs.python.org/3/builtins/stdtypes.html#str)

torch.cuda.tunable.get_results()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L507)

Return all TunableOp results.

Return type:

[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str), [float](https://docs.python.org/3/builtins/functions.html#float)]

torch.cuda.tunable.get_validators()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L512)

Return the TunableOp validators.

Return type:

[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]

torch.cuda.tunable.read_file(*filename=None*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L517)

Read results from a TunableOp CSV file.

If `filename` is not given, `get_filename()` is called.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)

torch.cuda.tunable.tune_gemm_in_file(*filename*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L558)

tune GEMM in file.

torch.cuda.tunable.mgpu_tune_gemm_in_file(*filename_pattern*, *num_gpus*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L1190)

Process one or more files and distribute work over one or more GPUs.

torch.cuda.tunable.set_rotating_buffer_size(*buffer_size*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L527)

Set rotating buffer size to this value in MB, if the buffer size is greater than zero.

If less than zero, query L2 cache size. If equal to zero, means deactivate rotating buffer.

torch.cuda.tunable.get_rotating_buffer_size()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L535)

Get the rotating buffer size in bytes.

A negative value passed to `set_rotating_buffer_size()` resolves to the
L2 cache size, which is what this returns in that case.

Return type:

[int](https://docs.python.org/3/builtins/functions.html#int)

torch.cuda.tunable.set_numerical_check_tolerances(*enable*, *atol=1e-05*, *rtol=1e-05*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L544)

Set the atol and rtol values in numeric check

torch.cuda.tunable.dynamic_dims_mask(*M=False*, *N=False*, *K=False*, *BATCH=False*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L472)

Context manager that wraps a scope with a per-call dynamic-dims mask.

Each TunableOp GEMM call inside the scope uses the given mask when
computing its wildcard signature; outside the scope the legacy
concrete-only behavior applies.

Return type:

[*Iterator*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Iterator)[None]

torch.cuda.tunable.wildcard_fallback_enable(*val=True*)[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L307)

Enable wildcard fallback for TunableOp runtime dispatch.

When enabled and a concrete signature misses, the runtime scans persisted
wildcard entries for a token-pattern match. When disabled (the default),
only exact concrete lookups are performed, matching pre-wildcard behavior.

Also settable via `PYTORCH_TUNABLEOP_WILDCARD_FALLBACK=1`.

torch.cuda.tunable.wildcard_fallback_is_enabled()[[source]](https://github.com/pytorch/pytorch/blob/6ce66a32aad6805e67df0ca5dd343b0e59d362cd/torch/cuda/tunable.py#L319)

Returns whether wildcard fallback is enabled for TunableOp dispatch.

Return type:

[bool](https://docs.python.org/3/builtins/functions.html#bool)