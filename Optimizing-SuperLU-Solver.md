# Introduction
The parallel solver makes use of the SuperLU algorithm included in Scipy. SuperLU is significantly faster (2x to 3x) when running on openblas libraries than some others. The goal of this page is to check and make sure that SuperLU is compiled with the appropriate backend.

## Windows
Up to know, it seems that Scipy automatically takes the right libraries. Once people report issues with Scipy more information will follow.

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

## MacOS (ARM)
We are in the process of figuring out how to optimise SuperLU on MacOS. More information will follow.

## Linux
It is currently not known how Scipy runs on Linux.

## Compatibility table
SuperLU runs on all operating systems. The following table summarises the known compatibility of the direct solver libraries with different operating systems and CPU architectures.

|    OS   | Arch. | PyPARDISO | SuperLU | SuperLU (OpenBLAS) |
| ------- | ----- | --------- | ------- | ------------------ |
| Windows | Intel |     ✅    |    ✅    | ✅ |
| Windows |  AMD  |     ❓     |    ✅    | ❓ |
| MacOS   | Intel |     ✅    |    ✅    | Python <=3.11 |
| MacOS   |  ARM  |     ❌    |    ✅    | ❓ |
| Linux   | Intel |     ❓     |    ✅    | ❓ |
| Linux   |  AMD  |     ❓     |    ✅    | ❓ |
