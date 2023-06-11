Build from source

Information required to build our software and dependencies from source is within.

Our dependencies in June 2023:

- [faiss](https://github.com/facebookresearch/faiss)

# Dependency build notes

This page contains information required to build dependencies for Debian 11. It appears most people like or tolerate `Conda`. As our filesystem is deployed `read-only`, using `conda` is not viable. This is a list of the packages and their relevant build notes.

## Build `faiss`

Dependencies:

- CUDA and its compilers (binary distribution)
- Intel OneAPI MKL (binary distribution)
- numpy (python)
- swig (python)

We build `faiss` from source as the `pypy` versions of `faiss` don't appear to work for us. The [faiss install documentation](https://github.com/facebookresearch/faiss/blob/main/INSTALL.md#building-from-source) states that the Intel OneAPI MKL offers the best performance. I have not measured if this is accurate or outperforms the [NVIDIA HPC SDK](https://developer.nvidia.com/hpc-sdk).

- Install python dependencies:

```
sdake@beast-05:~/repos$ pip install numpy swig
```

- Install `NVIDIA CUDA`:

```
sdake@beast-05:~ $  curl -LO https://developer.download.nvidia.com/compute/cuda/repos/debian11/x86_64/cuda-keyring_1.1-1_all.deb
sdake@beast-05:~ sudo apt update
sdake@beast-05:~ sudo apt install cuda
```

- Install `Intel OneAPI`:

I found these [MKL Installation instructions](https://www.intel.com/content/www/us/en/developer/articles/guide/installing-free-libraries-and-python-apt-repo.html) instructions as I went to write this wiki page. They differ and appear aged compared to my environment.

- Create `/etc/apt/sources/intel-oneapi.list`:

```
deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main
```

- Clone the latest main of `faiss`:

```
sdake@beast-05:~/repos$ git clone https://github.com/facebookresearch/faiss
```

- Set environment's PATH and override it all with the Intel OneAPI environment loader:

```
sdake@beast-05:~/repos$ export PATH=$PATH:$HOME/.local/bin:/usr/local/cuda/bin
sdake@beast-05:~/repos/faiss$ source /opt/intel/oneapi/setvars.sh
```

- Configure `faiss` using `cmake`:

```
cmake -B build . -DBUILD_SHARED_LIBS=ON -DFAISS_ENABLE_GPU=ON -DFAISS_ENABLE_PYTHON=ON -DFAISS_ENABLE_RAFT=OFF -DBUILD_TESTING=ON -DBUILD_SHARED_LIBS=ON -DFAISS_ENABLE_C_API=ON -DCMAKE_BUILD_TYPE=Release -DFAISS_OPT_LEVEL=avx2
```

If you have multiple `blas` libraries installed, you may find it wise to set the `blas` [library type](https://cmake.org/cmake/help/latest/module/FindBLAS.html#blas-lapack-vendors) by adding the `cmake` override `-DBLA_VENDOR=Intel10_64_dyn`. Please note `RAFT` has its own `chain-of-pain` dependency requirements. Maybe alter.

- Build `faiss`:

```
make -C build -j faiss
make -C build -j swigfaiss
(cd build/faiss/python && python setup.py install)
```

- Install `faiss`:
```
make -C build install
```