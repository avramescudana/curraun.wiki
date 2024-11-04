## Introduction
Welcome to the installation guide for Curraun, a PyGlasma GPU solver. This document will help you set up and run ```curraun``` on your local machine.

## Prerequisites
Before you begin, ensure you have met the following requirements:
- [Python](https://www.python.org/downloads/), version >= 3.9 recommended
- [Anaconda](https://www.anaconda.com/distribution/)
- [CUDA](https://developer.nvidia.com/cuda-toolkit) capable [NVIDIA GPU](https://developer.nvidia.com/cuda-gpus) and drivers

## Installation Steps

### Step 1: Check CUDA version
If you intend to use the GPU version of the code, you need a CUDA compatible NVIDIA graphics card. Additionally, GPU drivers must be installed. 
To check the CUDA version, use the following commands:
```bash
nvidia-smi
nvcc --version
```
Remember the CUDA version `$CUDA_VERSION`, as it will be important for the installation of `CuPy`.

### Step 2: Clone the repository
```bash
git clone https://github.com/avramescudana/curraun.git
cd curraun
```

### Step 3: Install dependencies
There are 2 options to install the necessary packages, using `conda` or `pip` as package managers.

#### Option 1: Using `conda`
1. **Create a custom Python environment**
   ```bash
   mkdir $LOCATION/condacurraun
   conda create --prefix $LOCATION/condacurraun
   conda activate $LOCATION/condacurraun
   ```
   Replace `$LOCATION` with your desired location.

2. **Install Python**

   Install the latest Python version compatible with `CuPy` according to the [`CuPy` documentation](https://docs.cupy.dev/en/stable/install.html#installation):
   ```bash
   conda install python=3.12
   ```

3. **Install CUDA for Python and the CUDA toolkit**

   Install `CuPy` and the `CUDA Toolkit` compatible with your `$CUDA_VERSION`:
   ```bash
   conda install -c conda-forge cupy cudatoolkit=$CUDA_VERSION
   ```
   Note: As of Dec 23, the latest version of the `CUDA Toolkit` available through the Anaconda channel `conda-forge` is 11.8. If your `$CUDA_VERSION` is >= 11.8, install this one.

4. **Install the remaining necessary packages**
- The following packages are mandatory for the `main` branch
   ```bash
   conda install numba numpy tqdm pickle
   ```
- The following packages are for plotting and using interactive notebooks
   ```bash
   conda install matplotlib seaborn jupyter
   ```
- The following packages are needed for the `wong` branch
   ```bash
   conda install scipy
   ```

#### Option 2: Using `pip`
For this installation, you may use your local Python with version >= 3.6, for older versions ```numba``` isn't be compatible. If you need a specific custom version `$PYTHON_VERSION` of Python, you may install one using ```conda```:
```bash
mkdir condapython$PYTHON_VERSION
conda create --prefix $LOCATION/condapython$PYTHON_VERSION/
conda activate $LOCATION/condapython$PYTHON_VERSION
conda install python=$PYTHON_VERSION
```

1. **Install CUDA for Python and the CUDA toolkit**
   Use `pip` to install both `CuPy` and `CUDA Toolkit`. Carefully check the [documentation](https://docs.cupy.dev/en/stable/install.html#installing-cupy-from-pypi) and choose the version of `cupy-cudaXYZ` compatible with your `$CUDA_VERSION`:
   ```bash
   pip install cupy-cudaXYZ
   ```

2. **Install the remaining necessary packages**
- The same packages as in Step 4 for the `conda` installation, install them using `pip`, for example
   ```bash
   pip install numba 
   ```

### Step 4: Verify Installation
Launch a Jupyter Notebook to ensure everything is working:
```bash
jupyter notebook
```
The notebooks may be found in the folder [notebooks](https://github.com/avramescudana/curraun/tree/master/notebooks).

## Troubleshooting
If you encounter any issues, contact the maintainers.