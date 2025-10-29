This guide explains how to install GNU Radio, UHD, and the gr-doa module using a local installation prefix instead of a system-wide setup.
The main advantage of this approach is that it allows you to run multiple versions of these tools side by side without interfering with each other.

## 🛠️ General Setup
```bash
sudo apt update
``` 
Install the GNU Radio &amp; UHD dependencies depending on the Linux version as
shown in the link:
[Installation Guide GNU Radio + UHD](https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux)

Create a new folder on your Linux machine & go into the newly created directory. 
```bash
mkdir -p ~/workarea/
mkdir -p ~/workarea/installs
cd workarea
```
## Installation UHD with prefix:
``` bash
git clone --recursive https://github.com/EttusResearch/uhd
cd ~/workarea/uhd/
cd host
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=~/workarea/installs ../
make -j$(nproc)
make test
make install
```

## Configuring USB for UHD:
``` bash 
cd ~/workarea/uhd/host/utils
sudo cp uhd-usrp.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Installation GNU Radio with prefix:
``` bash
sudo apt install libspdlog-dev pybind11-dev libvolk-dev libsndfile1-dev
cd ~/workarea/
git clone --recursive https://github.com/gnuradio/gnuradio
cd ~/workarea/gnuradio
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=~/workarea/installs -DUHD_DIR=~/workarea/installs/lib/cmake/uhd/ -DUHD_INCLUDE_DIRS=~/workarea/installs/include -DUHD_LIBRARIES=~/workarea/installs/lib/libuhd.so ../
make -j$(nproc)
make test
make install
``` 
## Create an Environment Setup File
``` bash 
cd ~/workarea/installs
touch setup.env
nano setup.env
```
### write the environment variables to the file
``` bash
LOCALPREFIX=~/workarea/installs
export PATH=$LOCALPREFIX/bin:$PATH
export LD_LOAD_LIBRARY=$LOCALPREFIX/lib:$LD_LOAD_LIBRARY
export LD_LIBRARY_PATH=$LOCALPREFIX/lib:$LD_LIBRARY_PATH
export PYTHONPATH=$LOCALPREFIX/lib/python3.12/site-packages:$PYTHONPATH
export PYTHONPATH=$LOCALPREFIX/lib/python3.12/dist-packages:$PYTHONPATH
export PKG_CONFIG_PATH=$LOCALPREFIX/lib/pkgconfig:$PKG_CONFIG_PATH
export UHD_RFNOC_DIR=$LOCALPREFIX/share/uhd/rfnoc/
export UHD_IMAGES_DIR=$LOCALPREFIX/share/uhd/images
```
You have to source the setup.env file everytime you want to use this full configuration. 
```bash
source setup.env
```


## Setup for gr-doa OOT Module with Python Virtual Environment
``` bash

# Install system dependencies
sudo apt update
sudo apt install -y \
    python3-venv \
    libarmadillo-dev \
    octave \
    python3-scipy
```
## Clone the Project and Set Up the Python Virtual Environment
``` bash
# Clone the repository
cd ~/workarea
git clone https://github.com/EttusResearch/gr-doa.git
cd gr-doa

# Create and activate the virtual environment
python3 -m venv venv
source venv/bin/activate

# Upgrade pip and install Python dependencies
pip install --upgrade pip
pip install "numpy<2" scipy oct2py pyserial
```
## Build and Install gr-doa
``` bash
# Create build directory
mkdir build
cd build

# Configure CMake (including NumPy headers)
cmake -DPYTHON_EXECUTABLE=$VIRTUAL_ENV/bin/python \
      -DCMAKE_INSTALL_PREFIX=~/workarea/installs \
      -DGnuradio_DIR=~/workarea/installs/lib/cmake/gnuradio \
      -DCMAKE_CXX_FLAGS="-I$($VIRTUAL_ENV/bin/python -c 'import numpy; print(numpy.get_include())')" \
      ../

# Compile, test, and install
make -j$(nproc)
make test
make install
```
## Managing the Virtual Environment
``` bash
# To activate:
source ~/workarea/gr-doa/venv/bin/activate

# To deactivate:
deactivate
```
## Run GNU Radio
``` bash
gnuradio-companion
```
## For the full bring-up and demonstration process, please refer to the [DoA X440 (main)](https://github.com/EttusResearch/gr-doa/wiki/DoA-X440-%28main%29) wiki page.