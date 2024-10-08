#### Check CUDA version
If you intend to use the GPU version of the code, you need a [CUDA](https://www.nvidia.com/en-gb/geforce/technologies/cuda/)-capable NVIDIA graphics card. Additionally, GPU drivers have to be installed. Assuming they are, check the CUDA version using

```
nvidia-smi
```

and the CUDA drivers version (they should in principle match the CUDA version) with

```
nvcc --version
```

Remember the CUDA version `$CUDA_VERSION`, this will be important in the next step, especially for the installation of `CuPy`. 

All the Python packages used by `curraun` can be intalled with your preffer Python package manager. Here we present a brief tutorials using `conda` and `pip`.

#### Using `conda`
You can install all dependencies with [Anaconda](https://www.anaconda.com/distribution/). If Anaconda is not installed, follow the tutorial [install Anaconda](https://docs.anaconda.com/free/anaconda/install/index.html). 

Equipped with a functional Anaconda, proceed to install the necessary packages. First, create a custom Python environment

```
mkdir $LOCATION/condacurraun
conda create --prefix $LOCATION/condacurraun
conda activate $LOCATION/condacurraun
```

where `$LOCATION` is your desired location. Then, install the Python version you prefer. Here we install the latest Python version compatible with `CuPy` according to the [`CuPy` documentation](https://docs.cupy.dev/en/stable/install.html#installation).

```
conda install python=3.12
```

Now install `CuPy` and the `CUDA Toolkit` compatible with your `$CUDA_VERSION`

```
conda install -c conda-forge cupy cudatoolkit=$CUDA_VERSION
```

It turns out that at this date *(Dec 23)* the latest version of the `CUDA Toolkit` available through the Anaconda channel `conda-forge` is 11.8, [link here](https://anaconda.org/conda-forge/cudatoolkit) so if your `$CUDA_VERSION`>=11.8, install this one. The installation with `pip` has newer versions of `CUDA Toolkit` but this should't be a problem. 

Finally, install the remianing necessary packages. Conda should take care of the package version but lately it has been slow so prepare to wait for a while... A possible sollution would be [Libmamba](https://www.anaconda.com/blog/a-faster-conda-for-a-growing-community).
- [ ] Look into `Libmamba`

```
conda install numba tqdm matplotlib jupyter
```

- [ ] Check if these are all the necessary packages
- [ ] Split the packages into mandatory (like `numba`) and auxiliary (like `matplotlib`)
- [ ] Create a [Conda environment YAML file](https://saturncloud.io/blog/how-to-create-a-conda-environment-based-on-a-yaml-file-a-guide-for-data-scientists/) to install all these packages in one go

#### Using pip

For this installation, you may use your local Python>=3.6, otherwise `Numba` won't be compatible, [link here](https://numba.pydata.org/numba-doc/dev/user/installing.html). In case you run on a remote server where you don't have acces to installing a specific custom version `$PYTHON_VERSION` of Python, you may install one using Conda

```
mkdir condapython$PYTHON_VERSION
conda create --prefix $LOCATION/condapython$PYTHON_VERSION/
conda activate $LOCATION/condapython$PYTHON_VERSION
conda install python=$PYTHON_VERSION
```

Then, use `pip` to install both `CuPy` and `CUDA Toolkit`. Carefully check the [documentation](https://docs.cupy.dev/en/stable/install.html#installing-cupy-from-pypi) and choose the version of `cupy-cudaXYZ` compatible with your `$CUDA_VERSION`

```
pip install cupy-cudaXYZ
```

Finally, install the remaning packages

```
pip install numba tqdm matplotlib jupyter
```

- [ ] Check if these are all the necessary packages