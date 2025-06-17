==Introduction
The parallel solver makes use of the SuperLU algorithm included in Scipy. SuperLU is significantly faster (2x to 3x) when running on openblas libraries than some others. The goal of this page is to check and make sure that SuperLU is compiled with the appropriate backend.

=Windows
Up to know, it seems that Scipy automatically takes the right libraries. Once people report issues with Scipy more information will follow.

=MacOS (Intel)
On older MacOS Intel systems it is known that Scipy doesn't always install Scipy with the right backend. For that reason we propose the following recipe.
* Python version <=3.12
Then 
```
pyenv install 3.12.3
pyenv local 3.12.3
pip install "scipy>=1.12"          # pulls MKL wheel
pip install scipy-openblas         # or doraa-scipy-openblas wheel
```

=MacOS (ARM)
We are in the processof figuring out how to optimize SuperLU on MacOS. More information will follow.

=Linux
It is currently not known how Scipy runs on Linux.

