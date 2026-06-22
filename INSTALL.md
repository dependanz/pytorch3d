# Installation


## Requirements

### Core library

The core library is written in PyTorch. Several components have underlying implementation in CUDA for improved performance. A subset of these components have CPU implementations in C++/PyTorch. It is advised to use PyTorch3D with GPU support in order to use all the features.

- Linux or macOS or Windows
- Python 3.9 or later
- PyTorch 2.1 or later (tested through 2.11). Install a build that matches your CUDA toolkit, as explained at pytorch.org.
- torchvision that matches the PyTorch installation. You can install them together as explained at pytorch.org to make sure of this.
- gcc & g++ ≥ 4.9 on Linux/macOS, or Microsoft Visual C++ (Visual Studio 2019 or 2022) on Windows
- [ioPath](https://github.com/facebookresearch/iopath)
- If CUDA is to be used, use a version which is supported by the corresponding pytorch version and at least version 9.2.
- If CUDA older than 11.7 is to be used and you are building from source, the CUB library must be available. We recommend version 1.10.0. (CUB ships inside the CUDA toolkit from 11.7 onward, so no separate download is needed for newer CUDA.)

The runtime dependencies can be installed by running:
```
conda create -n pytorch3d python=3.12
conda activate pytorch3d
# Install a PyTorch build matching your CUDA toolkit; see https://pytorch.org/get-started/
pip install torch torchvision
pip install iopath
```

For the CUB build time dependency, which you only need if you have CUDA older than 11.7, if you are using conda, you can continue with
```
conda install -c bottler nvidiacub
```
Otherwise download the CUB library from https://github.com/NVIDIA/cub/releases and unpack it to a folder of your choice.
Define the environment variable CUB_HOME before building and point it to the directory that contains `CMakeLists.txt` for CUB.
For example on Linux/Mac,
```
curl -LO https://github.com/NVIDIA/cub/archive/1.10.0.tar.gz
tar xzf 1.10.0.tar.gz
export CUB_HOME=$PWD/cub-1.10.0
```

### Tests/Linting and Demos

For developing on top of PyTorch3D or contributing, you will need to run the linter and tests. If you want to run any of the notebook tutorials as `docs/tutorials` or the examples in `docs/examples` you will also need matplotlib and OpenCV.
- scikit-image
- black
- usort
- flake8
- matplotlib
- tdqm
- jupyter
- imageio
- fvcore
- plotly
- opencv-python

These can be installed by running:
```
# Demos and examples
conda install jupyter
pip install scikit-image matplotlib imageio plotly opencv-python

# Tests/Linting
conda install -c fvcore -c conda-forge fvcore
pip install black usort flake8 flake8-bugbear flake8-comprehensions
```

## Installing prebuilt binaries for PyTorch3D

> **Note:** The prebuilt conda packages and wheels below are legacy artifacts
> published for old PyTorch/Python combinations (e.g. PyTorch 1.11, Python
> 3.8/3.9) and are not updated for current releases. For modern PyTorch and
> Python (3.9+), build from source as described in
> [Building / installing from source](#building--installing-from-source).

After installing the above dependencies, run one of the following commands:

### 1. Install with CUDA support from Anaconda Cloud, on Linux only

```
# Anaconda Cloud
conda install pytorch3d -c pytorch3d
```

Or, to install a nightly (non-official, alpha) build:
```
# Anaconda Cloud
conda install pytorch3d -c pytorch3d-nightly
```

### 2. Install wheels for Linux
We have prebuilt wheels with CUDA for Linux for PyTorch 1.11.0, for each of the supported CUDA versions,
for Python 3.8 and 3.9. This is for ease of use on Google Colab.
These are installed in a special way.
For example, to install for Python 3.8, PyTorch 1.11.0 and CUDA 11.3
```
pip install --no-index --no-cache-dir pytorch3d -f https://dl.fbaipublicfiles.com/pytorch3d/packaging/wheels/py38_cu113_pyt1110/download.html
```

In general, from inside IPython, or in Google Colab or a jupyter notebook, you can install with
```
import sys
import torch
pyt_version_str=torch.__version__.split("+")[0].replace(".", "")
version_str="".join([
    f"py3{sys.version_info.minor}_cu",
    torch.version.cuda.replace(".",""),
    f"_pyt{pyt_version_str}"
])
!pip install iopath
!pip install --no-index --no-cache-dir pytorch3d -f https://dl.fbaipublicfiles.com/pytorch3d/packaging/wheels/{version_str}/download.html
```

## Building / installing from source.
CUDA support will be included if CUDA is available in pytorch or if the environment variable
`FORCE_CUDA` is set to `1`.

> **Build isolation / `--no-build-isolation`.** PyTorch3D compiles a C++/CUDA
> extension whose ABI must match the PyTorch you run against, so PyTorch must
> already be installed in the target environment and the build must reuse it.
> Because modern `pip` builds in an isolated environment by default (which would
> not contain your PyTorch), pass `--no-build-isolation` to every install command
> below. Install `torch`, `torchvision` and the build tools
> (`pip install setuptools wheel ninja`) first.

### 1. Install from GitHub
```
pip install --no-build-isolation "git+https://github.com/facebookresearch/pytorch3d.git"
```
To install using the code of the released version instead of from the main branch, use the following instead.
```
pip install --no-build-isolation "git+https://github.com/facebookresearch/pytorch3d.git@stable"
```

For CUDA builds with versions earlier than CUDA 11, set `CUB_HOME` before building as described above.

**Install from Github on macOS:**
Some environment variables should be provided, like this.
```
MACOSX_DEPLOYMENT_TARGET=10.14 CC=clang CXX=clang++ pip install --no-build-isolation "git+https://github.com/facebookresearch/pytorch3d.git"
```

### 2. Install from a local clone
```
git clone https://github.com/facebookresearch/pytorch3d.git
cd pytorch3d && pip install -e . --no-build-isolation
```
To rebuild after installing from a local clone run, `rm -rf build/ **/*.so **/*.pyd` then `pip install -e . --no-build-isolation`. You often need to rebuild pytorch3d after reinstalling PyTorch. For CUDA builds with versions earlier than CUDA 11, set `CUB_HOME` before building as described above.

**Install from local clone on macOS:**
```
MACOSX_DEPLOYMENT_TARGET=10.14 CC=clang CXX=clang++ pip install -e . --no-build-isolation
```

**Install from local clone on Windows:**

From a "x64 Native Tools Command Prompt for VS 2019" or "...for VS 2022" (so that `cl.exe` and the MSVC environment are available), run:
```
cd pytorch3d
pip install -e . --no-build-isolation
```
Notes for Windows:
- Set `DISTUTILS_USE_SDK=1` if the build reports that the VC environment is activated but `DISTUTILS_USE_SDK` is not set.
- nvcc only accepts MSVC host-compiler versions up to those shipped with Visual Studio 2022; a newer Visual Studio toolset (e.g. VS 2026) fails nvcc's `host_config.h` check. Build with the VS 2022 toolset.
- Make sure the CUDA toolkit used to build matches the one your PyTorch was built against (point `CUDA_HOME`/`CUDA_PATH` at it).

After installing, you can run **unit tests**
```
python3 -m unittest discover -v -s tests -t .
```

# FAQ

### Can I use Docker?

We don't provide a docker file but see [#113](https://github.com/facebookresearch/pytorch3d/issues/113) for a docker file shared by a user (NOTE: this has not been tested by the PyTorch3D team).
