SystemFabricWorks/fio adds support for GPUDirect Storage to fio via the new cufile I/O engine.

The cufile I/O engine uses the GPUDirect Storage (GDS) cuFile API to perform
I/O directly against GPU buffers via nvidia-fs and a GDS-supported filesystem.

## Prerequisites

GPUDirect Storage (GDS) is obtained from here: https://developer.nvidia.com/gpudirect-storage

GDS requires a Tesla or better GPU, x86_64 CPU, Ubuntu OS 18 or 20, MOFED 5.1 and Mellanox HCA >= ConnectX-5.

## Configuration

As of GPUDirect Storage 0.9.0, the configure invocation is:

```
$ CFLAGS="-I/usr/local/cuda/include -I/usr/local/cuda/lib64" LDFLAGS="-L/usr/local/cuda/lib64" ./configure --enable-cufile
```
## Usage

cufile engine options:

    cufile_gpu_ids : colon-separated list of GPU-indexes to use, per subjob.
       If the quantity of IDs in the list is less than the quantity of subjobs,
       the last ID in the list will be used for remaining subjobs.

    cufile_posixio : if 1, the cufile engine will instead use POSIX I/O with
       CPU buffers and perform cudaMemcpy() as necessary. This provides
       relative performance for a CUDA application the uses POSIX I/O instead
       of the cuFile API.

Note that enabling validation necessitates cudaMemcpy() to populate
the GPU buffer on a write and populate the CPU buffer on a read.