# Introduction
One of the core philosophies of **EMerge** is that is should be easy to use and install without complicated package dependencies. 
Sadly, due to differences in compatibility of high performance libraries, this is not always as easy as we hope. Different Python versions on different operating systems with different package managers may see different results.

As far as we know, SuperLU will work on all operating systems. However, the OpenBLAS backend of Scipy that contains SuperLU is about 2 to 3 times faster than other backends. The level of optimisation with parallel threads also varies. Getting SuperLU to work with OpenBLAS is not always easy.

We are working on writing the solvers such that **EMerge** works "out of the box" as well as possible. To assist with optimization we have the following instructions.

## Checking the current backend
If you create your simulation with loglevel set to DEBUG `fem.Simulation3D(..., loglevel='DEBUG') as m:` you will be able to see which scipy BLAS dependencies are used (if any).
If you have a dependency used it looks like this.
```
2025-06-17 21:44:46.766 | DEBUG    |  -    Scipy BLAS Build Dependencies info:
2025-06-17 21:44:46.767 | DEBUG    |  -      - name: openblas
2025-06-17 21:44:46.767 | DEBUG    |  -      - found: True
2025-06-17 21:44:46.767 | DEBUG    |  -      - version: 0.3.21.dev
2025-06-17 21:44:46.767 | DEBUG    |  -      - detection method: pkgconfig
2025-06-17 21:44:46.767 | DEBUG    |  -      - include directory: /usr/local/include
2025-06-17 21:44:46.767 | DEBUG    |  -      - lib directory: /usr/local/lib
2025-06-17 21:44:46.767 | DEBUG    |  -      - openblas configuration: USE_64BITINT= DYNAMIC_ARCH=1 DYNAMIC_OLDER= NO_CBLAS= NO_LAPACK= NO_LAPACKE= NO_AFFINITY=1 USE_OPENMP= SANDYBRIDGE MAX_THREADS=3
```
Without OpenBLAS installed it looks like this:
```
2025-06-17 21:48:42.810 | DEBUG    |  -    Scipy BLAS Build Dependencies info:
2025-06-17 21:48:42.810 | DEBUG    |  -      - name: Accelerate
2025-06-17 21:48:42.810 | DEBUG    |  -      - found: True
2025-06-17 21:48:42.810 | DEBUG    |  -      - version: unknown
2025-06-17 21:48:42.810 | DEBUG    |  -      - detection method: extraframeworks
2025-06-17 21:48:42.810 | DEBUG    |  -      - include directory: unknown
2025-06-17 21:48:42.810 | DEBUG    |  -      - lib directory: unknown
2025-06-17 21:48:42.810 | DEBUG    |  -      - openblas configuration: unknown
2025-06-17 21:48:42.810 | DEBUG    |  -      - pc file directory: unknown
```

## Windows
For Intel machines, Windows seems to pick the right backends for standard Scipy installation through Pip or Conda. With AMD processors we currently don't know the performance.

## MacOS (Intel)
On older MacOS Intel systems it is known that Scipy doesn't always install Scipy with the right backend. For that reason we propose the following recipe courtesy of reddit user /u/Swipecat.
* Python version <=3.11
Uninstall existing scipy and numpy builds.
```
pip uninstall scipy
pip uninstall numpy
```
Then install the anaconda version of scipy and numpy
```
python -m pip install --pre -i https://pypi.anaconda.org/scipy-wheels-nightly/simple scipy
python -m pip install --pre -i https://pypi.anaconda.org/scipy-wheels-nightly/simple numpy
```

It is known that this installation may output the following line in your terminal when importing emerge.
```
/bin/sh: lscpu: command not found
```
As far as its known, this is harmless.

## MacOS (ARM)
We are in the process of figuring out how to optimise SuperLU on MacOS. More information will follow.

## Linux
It is currently not known how Scipy runs on Linux.

## Compatibility table
SuperLU runs on all operating systems. The following table summarises the known compatibility of the direct solver libraries with different operating systems and CPU architectures.

|  **OS** | **Arch.** | **PyPARDISO** | **SuperLU** | **SuperLU (OpenBLAS)** |
| ------- | ----- | --------- | ------- | ------------------ |
| Windows | Intel |     ✅    |    ✅    | ✅ |
| Windows |  AMD  |     ✅     |    ✅    | ❓ |
| MacOS   | Intel |     ✅    |    ✅    | Python <=3.11 |
| MacOS   |  ARM  |     ❌    |    ✅    | ❓ |
| Linux   | Intel |     ❓     |    ✅    | ❓ |
| Linux   |  AMD  |     ❓     |    ✅    | ❓ |

## Performance Metrics
The performance of Pardiso vs SuperLU vs OpenBLAS SuperLU on a larger frequency sweep depends on multiple factors. The total cores available, RAM-memory, number of degrees of freedom (DOF), cache etc etc all play a roll in determining how optimal libraries work. In general, for large frequency sweeps on smaller problems, parallel SuperLU processes are faster than PARDISO because they are able to use the cores more optimal that Pardiso. On larger problems with more DOFs, PARDISO outperforms SuperLU. However, SuperLU with an OpenBLAS backend tends to outperform PARDISO slightly. The following tests are done on a Macbook Pro 2019 with an Intel CPU.

Problem with 35kDOF
1. SuperLU: 55 seconds (4 threads + OpenBLAS)
2. PARDISO: 70 seconds
3. SuperLU: 85 seconds (4 threads, accelerate)

*PARDISO does not run well on multiple threads because it already uses multiple cores for the solution process*
