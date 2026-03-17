A Demo of Phase Synchronization Capability of Ettus Research's X440 USRP

## Table of Contents
- [Introduction](#introduction) 
- [Hardware](#Hardware)
- [Software](#Software)
- [Installation Guide](#installation-guide-for-gnu-radio-uhd--the-grdoa-oot-module)
- [Relative Phase Offset Estimation and Correction](#relative-phase-offset-estimation-and-correction) 
- [Direction-of-arrival Estimation: An Application](#direction-of-arrival-estimation-an-application) 
- [Acutator Control](#Actuator-control)
- [Extending the Array from 4 to 8 Antennas](#Extending-the-Array-from-4-to-8-Antennas)
- [Conclusion](#conclusion) 
- [References](#references)

# Introduction
This guide provides a hands‑on workflow for evaluating and demonstrating the phase‑synchronization performance of the USRP X440. You will measure the constant relative phase offsets between the four receive channels, compensate them using GNU Radio flowgraphs, and then apply the calibrated system to a real direction‑of‑arrival (DoA) estimation experiment using the MUSIC algorithm. Through this process, you will verify the X440’s ability to maintain phase coherence across channels and observe how accurate phase alignment enables high‑precision array signal processing.

## Generally we run two configurations:
### 1. Calibration Setup

<img alt="Four-way-Splitter drawio"
     src="https://github.com/user-attachments/assets/1eb25558-9879-41b6-8148-169262d00e38"
     width="100%"
     style="height:auto;" />

Figure 1: Four‑Channel Calibration Setup Using Power Splitter for Phase Offset Measurement
<br/>
The Calibration Setup (Figure 1) is used to measure the fixed, hardware‑dependent relative phase offsets between the four receive channels of the X440. Even though the X440 is phase‑coherent, each signal path still introduces a small, constant phase shift due to internal RF components and cable differences. By feeding the same reference tone into all channels through a power splitter, these offsets can be accurately measured and later compensated.

### 2. Demo setup

<img width="1220" alt="Fertig_Antennen drawio" 
     src="https://github.com/user-attachments/assets/2e992a64-a263-42ff-8597-c196fb4953dc" 
     style="max-width:100%; height:auto;" />

Figure 2: Linear Antenna Array Configuration for DoA Demonstration with the X440
<br/>
The Demo Setup (Figure 2) shows the actual antenna array configuration used for direction‑of‑arrival (DoA) experiments. After calibration, the X440 receives signals from four spatially separated antennas whose outputs are now phase‑aligned. This enables algorithms such as MUSIC or RootMUSIC to reliably estimate the angle of arrival of a transmitter. Without the initial calibration, the array response would be distorted, leading to incorrect angle estimates.

# Hardware
This section lists all hardware components required for the system and specifies what we used during testing.
If you plan to operate the setup with 8 antennas instead of 4, you will also need the additional components described in [extending the Array from 4 to 8 Antennas](#Extending-the-Array-from-4-to-8-Antennas).
In particular, make sure to get an 8‑way RF splitter instead of the 4‑way splitter required for the 4‑channel configuration.
### Computer
* **1 Computer** with GNU Radio & UHD installed  
Interfaces used:  
  * **2× Ethernet RJ45** – one for USRP X310 and one for the USRP X440 control connection  
  * **1× SFP+ → RJ45 “10G‑T” transceiver** - for the connection from the X310 for the connection to the RJ45 cable to the host PC
  * **1× SFP+ fiber** – for the data connection to the X440  

The setup was tested on the following desktop configuration:
* **Processor:**
* Intel® Core™ i7-3770 CPU @ 3.40 GHz  
* **Network Interface Card:** Intel® Ethernet Converged Network Adapter X520-DA2 (PCIe)  
  * **Speed:** Dual-port 10 Gigabit Ethernet (10GbE)  
* **Memory:** 16 GB DDR3 RAM (PC3-12800U)  
* **Motherboard/Chassis Identifier:** Dell Part Number 00F82W  
* **Onboard Ethernet:** 1 Gigabit Ethernet (1GbE)  

### Periphery
* **Keyboard**
* **Mouse**
* **Monitor**
* **HDMI** or Similar cable for the Monitor
* 2 x **IEC C13 power connector**
---

### Other Hardware
* **1 [USRP X440](https://www.ettus.com/all-products/usrp-x440/)**
    * **IEC C13 power connector**
    * **SFP+ DAC** Cable [784076-01](https://www.ni.com/en-gb/shop/category/cables.html?productId=232411)
    * **Cat6/Cat6a** Ethernet Cable
* **1 USRP** that covers the frequency range of interest (e.g., [USRP X310](https://www.ni.com/en-gb/shop/model/usrp-2944.html?srsltid=AfmBOopD_r8kqrESphfUseDNKHGHSdpRKUIu4E-m1A5QxWpTsb8-Hpo2) ( with UBX daughtercards)  
    * **IEC C13 power connector** + **Power Supply, 12V (USRP X300/X310)** 
    * **Cat6/Cat6a** Ethernet Cable
* 1 **SMA‑M to SMA‑M cable** — we used a 5 m SMA cable for easier placement of the transmitter antenna [SMA-SMA](https://www.mauritz.de/en/cable-assemblies/aircell-5/sma-male-sma-male/aircell-5-coaxial-cable-assemblies-sma-male-sma-male-5m?srsltid=AfmBOorUzCXfHSzjXIA66K1wUXpzokioV5zuUP6EJDWEJNNfRKDUcyHa)
* **4 SMA-M to SMA-M cables** – same length for better phase alignment we used ([783470-01](https://www.ni.com/en-gb/shop/category/cables.html?productId=118187), 2 m)  
* **4 MMPX to SMA cables** – same length [MMPX-SMA](https://www.mouser.de/ProductDetail/HUBER%2bSUHNER/MF86-11MMPX-11SMA-152mm?qs=Cv1v43EOJprWBJDb0Te%2FSQ%3D%3D)
* **1 [four-way power splitter](https://www.minicircuits.com/WebStore/dashboard.html?model=ZFRSC-4-842-S%2B&srsltid=AfmBOooS3_Lu_7jVHpr9e7fFdGyr3IMKG4-T3uaiFyuWWtc10oxXNrpw)** (e.g., Mini-Circuits ZFRSC-4-842+)  
> * _Get a 8-way splitter instead if you are setting up the 8 antenna system instead_
* 5 antennas: either **[VERT400](https://www.ettus.com/all-products/vert400/)** (446 MHz) or **[VERT2450](https://www.ettus.com/all-products/vert2450/)** (2.4 GHz), depending on the target frequency band
    * The better results where achived with the 2.4 GHz antennas
* A **linear array fixture** with adjustable antenna element spacing, equipped with four equal-length SMA‑M to MMPX cables to connect the antennas—secured by the fixture—to the TX/RX ports of the X440.  
    * For **446 MHz**, the wavelength is approximately 67.2 cm, giving a recommended λ/2 spacing of **33.6 cm**.  
    * For **2.4 GHz**, the wavelength is approximately 12 cm, giving a recommended λ/2 spacing of **6 cm**.
* (Optional) 4 band‑appropriate filter to prevent aliasing, depending on the operating frequency:
    * For 446 MHz: We used the **[VLFG‑400+](https://www.minicircuits.com/WebStore/dashboard.html?model=VLFG-400%2B)** low‑pass filter from Mini‑Circuits.
    * For 2.4 GHz: We used the **[SLP‑2950+](https://www.minicircuits.com/WebStore/dashboard.html?model=SLP-2950%2B)** low‑pass filter from Mini‑Circuits

<img width="1220" alt="Antenna Array Fixture" 
     src="https://github.com/user-attachments/assets/fee96776-3170-4809-bfb7-800883aa117e" 
     style="max-width:100%; height:auto;" />
Figure 3: Antenna array fixure for the 2.4 GHz Signal

### For using the actuator you will also need:
* **[BBC Micro:Bit](https://microbit.org/buy/bbc-microbit-single/)** 
* **[Waveshare 4-DOF Metal Robot Arm Kit for Micro:bit](https://www.waveshare.com/product/micro-bit-catalog/robot-arm-for-micro-bit.htm)**
> Alternatively, you may use another platform to control the servo motors.
* A **Webcam** that can be connected to the PC via USB (e.g. **[Logitech C920](https://www.logitech.com/de-de/shop/p/c920-pro-hd-webcam)**)
* **[USB cable](https://www.amazon.com/Amazon-Basics-Charging-Transfer-Gold-Plated/dp/B0719H12WD/ref=sr_1_1_ffob_sspa?dib=eyJ2IjoiMSJ9.u4AXSz8Sz0EpwsD8eIKg2WmCYoc452m-MPUWcNXlGuHZggIFmOHHbkwtzmQab5OIl7sgI_g8xDOwIROexjqfsUoXhte4i5rX9tzxSNBfJY_pBVMhTveiWolIvkj8t1GHBEewwUH2LBKujmtporg0VOYLBldCgjC0OitVC5brDU8gktqZls2tw5ZY-1hMmRALMNsE4Mxfq2xRKdI8gGDW_AwabXCsjXlFwhyxXmELlZc.udXjKk-N833TCBzrFpHj1jwD3UxcxN_usuG9eaXs67k&dib_tag=se&keywords=usb%2Btype%2Ba%2Bto%2Bmicro%2Bb&qid=1769694376&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)** Type‑A plug to USB Micro‑B plug
---

# Software
Below are the tested versions of the code and the associated dependencies.
### Basic Dependencies

    UHD >= 4.8.0.0
    gnuradio >= 3.11.0.0
    armadillo >= 12.6.7

### Dependencies Needed for QA Testing

    octave (Tested 8.4.0)
    octave-signal (Tested 1.4.6)
    scipy (Tested 1.16.0)
    oct2py (Tested 5.8.0)

### Dependencies Needed for actuator camera
    cv2 >= 4.11.0

### OSs Tested

    Ubuntu 24.04

## Recommended Terminal Emulator for Multi‑Console Workflows
When working with GNU Radio, UHD, and the DoA demonstration scripts, you will frequently run multiple Python flowgraphs in parallel. To make this process easier, we strongly recommend using Terminator, a terminal emulator designed specifically for managing many consoles at once. If you are familiar with tmux you can use it instead. 

**Install Terminator**
```bash
sudo apt install terminator
``` 
### Why Terminator?
Terminator allows you to:
* Run multiple consoles side by side
* Split panes horizontally or vertically
* Easily monitor transmitter, receiver, calibration, and visualization flowgraphs simultaneously
* Quickly close or reorganize panes during debugging
### Useful Terminator Controls
| Action                | Shortcut / Method                               |
|-----------------------|--------------------------------------------------|
| Split vertically      | `Ctrl` + `Shift` + `E`                           |
| Split horizontally    | `Ctrl` + `Shift` + `O`                           |
| Close the active pane | `Ctrl` + `Shift` + `W`                           |
| Open a new tab        | `Ctrl` + `Shift` + `T`                           |
| Switch between panes  | `Ctrl` + `Shift` + Arrow Keys                    |
| Right‑click menu      | Access layout, profiles, broadcast typing, etc.  |

# Installation Guide for GNU Radio, UHD & the gr‐doa OOT Module
This section provides a quick and straightforward method to install the gr-doa Out-Of-Tree (OOT) module system-wide. It is ideal for users who want to get started immediately without managing multiple versions or custom environments. By following these steps, you will have the module compiled and integrated with GNU Radio using the default system paths.

### Install All Required Dependencies
```bash
sudo apt update
sudo apt-get -y install python3-serial python3-venv libarmadillo-dev octave python3-scipy python3-pip \
libspdlog-dev libsndfile1-dev libthrift-dev pybind11-dev libvolk-dev autoconf automake build-essential \
ccache cmake cpufrequtils doxygen ethtool fort77 g++ gir1.2-gtk-3.0 git gobject-introspection gpsd \
gpsd-clients inetutils-tools libasound2-dev libboost-all-dev libcomedi-dev libcppunit-dev libfftw3-bin \
libfftw3-dev libfftw3-doc libfontconfig1-dev libgmp-dev libgps-dev libgsl-dev liblog4cpp5-dev \
libncurses6 libncurses-dev libpulse-dev libqt5opengl5-dev libqwt-qt5-dev libsdl1.2-dev libtool \
libudev-dev libusb-1.0-0 libusb-1.0-0-dev libusb-dev libxi-dev libxrender-dev libzmq3-dev libzmq5 \
ncurses-bin python3-cheetah python3-click python3-click-plugins python3-click-threading python3-dev \
python3-docutils python3-gi python3-gi-cairo python3-gps python3-lxml python3-mako python3-numpy \
python3-opengl python3-pyqt5 python3-requests python3-scipy python3-setuptools python3-six \
python3-sphinx python3-yaml python3-zmq python3-ruamel.yaml swig wget python3-pygccxml libjs-mathjax \
python3-pyqtgraph xvfb octave-signal
``` 
## Short Installation

### Create a Working Directory
```bash
cd $HOME
mkdir workarea
cd workarea
```

### Install UHD
**Clone UHD**
```bash
git clone https://github.com/EttusResearch/uhd
cd uhd
```
**Configure & Build UHD**
```bash
cd host
mkdir build
cd build

cmake ..
make -j8
make test
sudo make install
sudo ldconfig
```
**Update Library Path**
```bash
export LD_LIBRARY_PATH=/usr/local/lib
```
**Download UHD Firmware & FPGA Images**
```bash
sudo uhd_images_downloader
```
### Install GNU Radio
**Clone GNU Radio**
```bash
cd $HOME/workarea
git clone --recursive https://github.com/gnuradio/gnuradio
```
**Build GNU Radio**
```bash
cd gnuradio
mkdir build
cd build

cmake ../
make -j8
make test
sudo make install
sudo ldconfig
```
**Verify GNU Radio**
```bash
gnuradio-companion
```
### Install the gr‑doa OOT Module
```bash
cd $HOME/workarea
git clone https://github.com/EttusResearch/gr-doa
cd gr-doa
```
### Create a Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install "numpy<2" scipy oct2py pyserial pyyaml matplotlib
```
### Build, Test and install gr-doa
```bash
mkdir build
cd build
cmake .. -DPYTHON_EXECUTABLE="/home/yogi/workarea/gr-doa/venv/bin/python"
# Warnings during make are expected and harmless.
make -j"$(nproc)"

export PYTHONPATH="/usr/local/lib/python3.12/dist-packages:$PYTHONPATH"
export LD_LIBRARY_PATH="/usr/local/lib:/usr/local/lib64:$LD_LIBRARY_PATH"
ctest --output-on-failure

sudo make install
sudo ldconfig
```

## Long Installation
This part explains how to install GNU Radio, UHD, and the gr-doa module using a local installation prefix instead of a system-wide setup. The main advantage of this approach is that it allows you to run multiple versions of these tools side by side without interfering with each other.
### 🛠️ General Setup
**System update**
```bash
sudo apt update
``` 

Install the GNU Radio &amp; UHD dependencies depending on the Linux version as
shown in the link:
[Installation Guide GNU Radio + UHD](https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux)

**Create a working directory tree**
```bash
mkdir -p ~/workarea/
mkdir -p ~/workarea/installs
cd workarea
```
This creates a clean and isolated workspace
* ~/workarea --> source code of UHD, GNU Radio and gr-doa
* ~/workarea/installs --> local installation prefix 

### Installing UHD (local prefix):
**Clone UHD and configure build directory**
``` bash
git clone --recursive https://github.com/EttusResearch/uhd
cd ~/workarea/uhd/
cd host
mkdir build
cd build
```
Clones all the UHD repository including all required submodules.

**Configure, compile, and install UHD**
``` bash
cmake -DCMAKE_INSTALL_PREFIX=~/workarea/installs ../
make -j$(nproc)
make test
make install
```
* cmake: Configures UHD using the custom installation prefix.
* make -j$(nproc): Compiles UHD using all CPU cores.
* make test: Runs UHD’s integrated test suite.
* make install: Installs UHD into ~/workarea/installs (not system‑wide).


### Configuring USB for UHD:
**USB Permission Setup for UHD**
``` bash 
cd ~/workarea/uhd/host/utils
sudo cp uhd-usrp.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```
Installs udev rules so non‑root users can access USRP devices via USB.
Reloads system device rules so the changes take effect immediately.

### Installing GNU Radio (local prefix):
**Installing GNU Radio (local prefix)**
``` bash
sudo apt install libspdlog-dev pybind11-dev libvolk-dev libsndfile1-dev
```
Installs development packages needed by GNU Radio

**Clone and prepare GNU Radio**
``` bash
cd ~/workarea/
git clone --recursive https://github.com/gnuradio/gnuradio
cd ~/workarea/gnuradio
mkdir build
cd build
```
Fetches the latest GNU Radio source including all submodules and prepares a dedicated build directory.

**Configure, build, and install GNU Radio**
``` bash
cmake -DCMAKE_INSTALL_PREFIX=~/workarea/installs -DUHD_DIR=~/workarea/installs/lib/cmake/uhd/ -DUHD_INCLUDE_DIRS=~/workarea/installs/include -DUHD_LIBRARIES=~/workarea/installs/lib/libuhd.so ../
make -j$(nproc)
make test
make install
``` 
This configuration links GNU Radio to the locally installed version of UHD, not the system one.
Then GNU Radio is compiled, tested, and installed into the same prefix folder.

### Create Environment Setup File
**Create the environment file**
``` bash 
cd ~/workarea/installs
touch setup.env
nano setup.env
```
Creates a file (setup.env) that will automatically configure all environment variables needed to use the local installation of UHD, GNU Radio, and gr‑doa.

### Write environment variables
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
This environment file ensures your shell uses the local versions of UHD & GNU Radio rather than the system’s default versions.
After sourcing setup.env, your terminal session is wired to the custom installation.

### Activate the environment
```bash
source setup.env
```
Loads all variables from setup.env into your shell.
Must be run **every time** before using locally installed USRP tools.


### gr-doa OOT Module Setup
``` bash
# Install system dependencies
sudo apt update
sudo apt install -y \
    python3-venv \
    libarmadillo-dev \
    octave \
    python3-scipy
```
Installs required system dependencies for:
* C++ matrix computations (Armadillo)
* Optional QA testing (Octave)
* Python scientific stack (SciPy)
* Python virtual environments

# Clone gr-doa and set up Python venv
**Clone repository**
``` bash
cd ~/workarea
git clone https://github.com/EttusResearch/gr-doa.git
cd gr-doa
```
Downloads the gr‑doa OOT module into your workspace.
**Create and activate virtual environment**
``` bash
# Create and activate the virtual environment
python3 -m venv venv
source venv/bin/activate

# Upgrade pip and install Python dependencies
pip install --upgrade pip
pip install "numpy<2" scipy oct2py pyserial pyyaml matplotlib
```

### Build and Install gr-doa
**Configure and build**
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
# Warnings during make are expected and harmless.
make -j$(nproc)
make test
make install
```
* Points CMake to your local GNU Radio installation
* Ensures it uses Python from your virtual environment
* Injects NumPy header paths
* Compiles, tests, and installs the gr‑doa module into your local prefix

### Virtual Environment Management
``` bash
# To activate:
source ~/workarea/gr-doa/venv/bin/activate

# To deactivate:
deactivate
```
How to manually activate or exit the virtual environment used by gr‑doa at any time.
# Launch GNU Radio Companion
``` bash
gnuradio-companion
```
Starts the GNU Radio graphical interface.
After sourcing setup.env, it uses the locally installed version of GNU Radio.

<img alt="Process of running the programs"
     src="https://github.com/user-attachments/assets/d36f05f1-346b-4cca-bdd9-99669422a3a3"
     width="100%"
     style="height:auto;" />

Figure 4: Workflow diagram showing the required programs and the order in which they must be executed.

## Relative Phase Offset Estimation and Correction
To fully leverage this capability in phase-sensitive applications such as beamforming or direction-of-arrival (DoA) estimation, the first step is to estimate the constant, repeatable relative phase offsets between the four receive channels. These offsets result from fixed hardware path differences and must be characterized for accurate signal processing. Be aware that this step only needs to be done once for the setup as long as your cables, device or filters don't change. 

### For this step the following items are needed:
* **1 Computer** with GNU Radio & UHD installed + suitable interfaces (Ethernet)  
  > You can find the installation guide and dependencies for the OOT module [here](#installation-guide-for-gnu-radio-uhd--the-grdoa-oot-module)
* **1 USRP X440**  
* **1 USRP** that covers the frequency range of interest (e.g., USRP X310 with UBX daughtercards)  
* **1 SMA-M to SMA-M cable** to connect the splitter input
* **4 SMA-M to SMA-M cables**
* **4 MMPX to SMA cables**
* **1 four-way power splitter**
* *(Optional)* A filter for your frequency range to prevent aliasing
* **2× Ethernet RJ45**
* **1× SFP+ → RJ45 “10G‑T” transceiver**
* **1× SFP+ fiber**

<img alt="Calibration Overview"
     src="https://github.com/user-attachments/assets/f5034ba5-c905-4ad1-9928-6d671b63593d"
     width="100%"
     style="height:auto;" />
Figure 5: Overview of the calibration setup deployed

### Then
1. Connect the USRP X310 TX/RX channel to the input port of the power splitter using an SMA cable.  
2. Connect the four output ports of the power splitter to four SMA-M to SMA-M cables.  
3. Attach each SMA-M to SMA-M cable to its respective filter.  
4. Connect each filter to the corresponding MMPX to SMA cable.  
5. Connect the MMPX to SMA cables to the X440 TX/RX ports using the four MMPX connections:  
   > Connect the MMPX cables to the X440’s input ports in sequential order, starting from the left. For example:  
   > When using 4 channels: connect to A0, A1, A2, A3 with length-matched cables.  
6. Connect the X440 to the desktop:  
   * Use one RJ45 cable for control communication.  
   * Use a QSFP28 connection for high-speed data transfer.  
7. Access the X440 via SSH and load the FPGA image:  
   ```bash
   uhd_image_loader --args type=x4xx,addr=127.0.0.1,fpga=X4_200
8. Connect the USRP X310 to the desktop:
   * Use an SFP+ fiber cable + adapter for 10 Gigabit Ethernet (10GbE) connectivity.

### Configure the Transmitter
* On the host PC connected to the **transmitter**, open the GNU Radio flowgraph:
`gr-doa/apps/Narrowband-Flowgraphs/phase_offset_measurement_correction/run_DoA_transmitter.grc`
To open the file, launch **GNU Radio Companion**, go to **File → Open**, and select the flowgraph.  
Next, adjust the following parameters in the `input_variables` block to match your specific use case:

  - Parameters used for the **PMR446** Band:  
    - _Tone Frequency:_ 5 kHz  
    - _Sample Rate:_ 1 MHz  
    - _Center Frequency:_ 446031250 Hz  

  - Parameters used for the **2.4 GHz** Band:  
    - _Tone Frequency:_ 5 kHz  
    - _Sample Rate:_ 1 MHz  
    - _Center Frequency:_ 2.495 GHz  


  After setting the parameters, **generate the Python file** for the flowgraph by clicking the **Build (gear icon)** button in the GNU Radio GUI.  
  Once the Python file is created, you can **run the transmitter** by executing the generated Python script in a seperated console. <br>
  **!! Best Practice: Run all flowgraphs as Python scripts in separate consoles rather than directly from the GNU Radio GUI. !!**

<img width="960" height="504" alt="grafik" src="https://github.com/user-attachments/assets/3cae75fc-f3b3-4c7e-86c2-35f19a4885a5" />
<br/>
Figure 6: Running the programms in multiple consoles 
<br/>

* **Now run the newly created run_DoA_transmitter.py. Keep it running for the next steps.**
* In the host PC connected to the receiver, open `estimate_constant_phase_offsets_and_save.grc` in `apps/Narrowband-Flowgraphs/phase_offset_measurement_correction`. Ensure that tone frequency, sample rate and center frequency are the same as those at the transmitter. Configure the IP address of the radio and the path where the config file containing phase offset values will be stored. Execute the flowgraph. Close the popup-window afterwards. 
<img alt="Screenshot 2026-03-17 at 14-28-36 Setup mp4" src="https://github.com/user-attachments/assets/22c39fc0-8cc8-4656-b0ae-21625aa3a6bb" style="max-width:50%; height:auto;" />
<br/>
Figure 7: estimate constant phase offsets and save
<br/>
* In the host PC connected to the receiver, open `view_op_with_corrected_phase_offsets.grc` in `apps/Narrowband-Flowgraphs/phase_offset_measurement_correction`. Ensure that parameters such as sample rate, tone frequency etc. are the same values as `estimate_constant_phase_offsets_and_save.grc`. Run the flowgraph and verify that the phases offsets are corrected. Close the popup-window afterwards.

<img src="https://github.com/user-attachments/assets/fe94de49-abda-4028-b379-1b39da3881e0" alt="Figure: View the X440 received streams with corrected phase offsets" style="max-width:50%; height:auto;" />

<br/>
Figure 8: view_op_with_corrected_phase_offsets.grc
<br/>

* Now open calculate_phase_sync_accuracy.grc in apps/Narrowband-Flowgraphs/phase_offset_measurement_correction to view the measured phase offsets. Ensure that parameters such as sample rate, tone frequency etc. are the same values as `estimate_constant_phase_offsets_and_save.grc`. Configure the path where the config file containing corrected phase offset values will be stored. Run the flowgraph and open the config file to determine the accuracy of phase offset correction.

The relative phase offsets between antenna ports are now estimated and stored for use in an applicaiton for the X440. It can now receive signals to be processed by any array signal processing application that requires accurate phase synchronization between receive channels. To demonstrate this feature, we will show two direction-of-arrival (DoA) estimation algorithms in action. 

## Direction-of-arrival Estimation: An Application
In the following section `D` refers to the number of transmitters or directions. A plane wave is an RF wave observed in the far field.
The following section provides a brief overview of the MUSIC and RootMUSIC algorithms. For more detailed information, please refer to the [whitepaper](https://github.com/EttusResearch/gr-doa/tree/master/docs/whitepaper).

Multiple Signal Classification (MUSIC) was one of the earliest algorithms developed for DoA estimation. It requires that the following assumptions are satisfied:

    1. the received waveform is narrowband,
    2. the received waveform consists of D plane-wave signals plus uncorrelated noise, 
    3. the number of plane-wave signals, D is known,
    4. the number of antenna elements, N is at least equal to D+1 and
    5. the inputs received across the antenna array for the purpose of DoA estimation are phase-aligned.

MUSIC processes the sample correlation matrix constructed using samples received by an antenna array, determines the noise subspace of the matrix and estimates the DoA of a target to be the arg-max. of a pseudo-spectrum. Root-MUSIC, which is a variant of MUSIC algorithm estimates the DoA of a target to be a root of a polynomial function constructed using the correlation matrix and satisfies certain criteria.

The modules that implement MUSIC and Root-MUSIC algorithm utilize the relative phase offsets computed in the previous step. They are developed using GNU Radio framework. For a simulation example that demonstrates the application of MUSIC algorithm, please see `gr-doa/apps/simulations/run_MUSIC_simulation.grc`. For a simulation example that demonstrates the application of Root-MUSIC algorithm, please see `gr-doa/apps/simulations/run_RootMUSIC_simulation.grc`. 

The detailed list of steps for MUSIC and Root-MUSIC demonstration using Ettus Research USRP X440, is shown below. 
In addition to the list of items indicated in the calibration step, we also require: 
1. 4 x VERT400 (for 446 MHz) antennas or the VERT2450 (for 2.4 GHz) (or other antennas of your choice. The choosen antennas should be isotrophic in the azimuth plane).
2. A transmitter for a continouous narrow band signal. We used a Baofeng-Bf-88e-Series for the 446 MHz range. 
3. A linear array fixture with adjustable antenna element separation distances, equipped with four equal-length SMA-M to MMPX cables to connect the antennas—secured by the fixture—to the TX/RX ports of the X440.
4. **Optional**: A metallic ground plane for the VERT400 antennas since they are a λ/4 monopole

IMPORTANT: It is strongly recommended that the antenna element separation is half-wavelength or lower depending on the tone center-frequency (e.g. 33,6 cm for 446 MHz antennas and 6 cm for 2.4 GHz antennas). Arranging antenna elements at larger distances leads to an aliasing effect and compromises the angle resolution capability of the DoA algorithms. The detailed list of steps for DoA demonstration are as follows: 
1. Disconnect the four cables currently connected to the splitter.  
2. Connect the transmitter cable to the single transmitter antenna.  
3. Connect the remaining four cables to the antenna array, ensuring the correct order:  
   - **ch0 → Ant0**  
   - **ch1 → Ant1**  
   - **ch2 → Ant2**  
   - **ch3 → Ant3**
4. Position the transmitter at a distance from the receiver antenna array and at a known angle.
5. In the host PC connected to the transmitter, open `run_DoA_transmitter_WiFi.grc` in `/apps/WiFi-Flowgraphs`. Provide values for tone frequency, sample rate and center frequency. Provide the IP address of the radio. Execute the flowgraph. You can also choose to use a different transmitter if preferred. <br>
**Important: Keep the transmitter running in the background for the entire runtime DoA estimation process.**
6. In the host PC connected to the receiver, open `calibrate_lin_array_WiFi.grc` in `/apps/WiFi-Flowgraphs`. Configure the flowgraph settings by providing the pilot target's DoA, the radio's ip-address etc. in input_variables. Choose the same parameters as in the Relative Phase Offset Estimation and Correction step. Select the path and config filename where the antenna array calibration coefficients will be stored. Execute the flowgraph.
7. Now, change the position of the transmitter and note the geometrical angle that is to be expected.
8. In the host PC connected to the receiver, open `run_MUSIC_calib_lin_array_WiFi.grc` in `/apps/WiFi-Flowgraphs`. Configure the flowgraph input_variables by providing with the same parameters as in the steps before. Make sure that the RelativePhaseOffsets & AntennaCalibration files are available. Please see the documentation tab of the blocks for more information on the arguments needed. Execute the flowgraph.
9. Verify that the angle of arrival as shown by the Number Sink. When conducting this experiment with a linear array, note that the visibility region is 0 to 180 degrees.

<p align="center">
  <img
    alt="Antenna Array relation to the senderantenna"
    src="https://github.com/user-attachments/assets/578b3ce9-e429-436e-af00-d6e2246d8717"
    width="50%">
  <br>
  Figure 9: Antenna Array setup that was used for testing
</p>

<p align="center">
  <img
    alt="Interpretation of the direction compared to the compass"
    src="https://github.com/user-attachments/assets/3ccc026a-203d-4538-8b6a-96a2fbb45a99"
    width="100%">
  <br>
  Figure 10: Interpretation of the direction compared to the compass
</p>

## Extending the Array from 4 to 8 Antennas
The gr‑doa framework and the X440 hardware are not limited to four receive channels. Although the original demonstration focuses on a 4‑element linear array, the system can be seamlessly extended to an 8‑element array, enabling improved spatial resolution and more robust DoA estimation.

### Software Configuration
To switch from 4 to 8 antennas, simply update the parameter
NumArrayElements within the Struct variable in each relevant GNU Radio flowgraph.

<p align="center">
  <img
    alt="NumArrayAntennas and where to adjust "
    src="https://github.com/user-attachments/assets/b62be106-68a9-46d1-95bf-0720192e665b"
    width="50%">
  <br>
  Figure 11: Parameter to change for 8 antennas
</p>

Update this parameter in the following flowgraphs:
Phase‑synchronization and calibration flowgraphs:
* _estimate_constant_phase_offsets_and_save.grc_
* _view_op_with_corrected_phase_offsets.grc_
* _calculate_phase_sync_accuracy.grc_
DoA algorithms (uncalibrated version):
* _run_MUSIC.grc_
* _run_RootMUSIC.grc_
Calibrated DoA workflow:
* _calibrate_lin_array.grc_
* _run_MUSIC_calib_lin_array.grc_
* _run_RootMUSIC_calib_lin_array.grc_

No additional modifications are required—the gr‑doa blocks automatically adapt to the new array size once the number of elements is updated.

**Adjusting the Sample Rate to Prevent Overflows**
When expanding the system from 4 to 8 channels, the total streaming throughput increases significantly. Depending on your host PC, network interface, and other running processes, this may result in UHD overflows. If overflows occur during calibration or DoA processing, you can safely reduce the sample rate without compromising the phase‑synchronization quality. 

### Additional Hardware Required
To physically expand the system to 8 antennas, add the following items:
* 4× SMA‑M to SMA‑M cables (equal length to the ones from the other setup)
* 4× MMPX to SMA cables (equal length to the ones from the other setup)
* 4× additional antennas, either:
> * VERT400 (446 MHz), or
> * VERT2450 (2.4 GHz) depending on your operating frequency
* 1× 8‑way power splitter instead of the 4‑way splitter used in the original setup
> This is required for proper calibration, since the reference tone must again be distributed equally to all receive channels.
* Updated linear array fixture for 8 uniformly spaced elements (λ/2 recommended)
Optional (but recommended depending on the band):
* 4 additional filters to prevent aliasing
> * For 446 MHz: Mini‑Circuits VLFG‑400+
> * For 2.4 GHz: Mini‑Circuits SLP‑2950+

With these additions, the full 8‑element array can be used for improved DoA accuracy, narrower beams, and higher robustness in multipath environments. The X440’s coherent architecture preserves relative phase as long as equal‑length RF paths are maintained.

### Connecting 8 Antennas to the X440
When extending from 4 to 8 channels, the connection procedure remains the same—you simply continue with the next four ports. The X440 provides eight RX ports organized in two banks of four:

**Bank A:** A0, A1, A2, A3
**Bank B:** B0, B1, B2, B3

Note: The X440 does not use port labels A4–A7. After A3, the next port is B0. 
**Connecting the MMPX Cables to the X440 (8‑Channel Version)**
After preparing the eight MMPX‑to‑SMA cables:
Connect each MMPX connector to the X440’s RX ports from left to right.
For 8 channels, the mapping is:
For 8‑channel operation on the X440, continue connecting MMPX cables in order across both RF banks:
* A0 → Ant0,
* A1 → Ant1,
* A2 → Ant2,
* A3 → Ant3,
* B0 → Ant4,
* B1 → Ant5,
* B2 → Ant6,
* B3 → Ant7.

### Connecting the 8 Antennas to the Array Fixture
Next, connect the SMA ends of the eight cables to the antenna elements in the same sequential order:
* ch0 → Ant0
* ch1 → Ant1
* ch2 → Ant2
* ch3 → Ant3
* ch4 → Ant4
* ch5 → Ant5
* ch6 → Ant6
* ch7 → Ant7

***
This preserves the correct spatial indexing of the antenna array, ensuring that MUSIC and RootMUSIC operate with the intended geometry.
> Tip:
> The indexing order (left‑to‑right or right‑to‑left) is arbitrary as long as it is consistent across all calibration and DoA flowgraphs. Pick one convention and follow it throughout the workflow.


## Actuator-control
### Install and setup access rights
```bash

# Install the camera dependency
sudo apt install python3-opencv

# Add the current user to the 'dialout' group
# (required for accessing serial ports)
sudo usermod -a -G dialout $USER

# Add the current user to the 'video' group
# (required for accessing video devices)
sudo usermod -a -G video $USER

# Reboot the system so the group changes take effect
sudo reboot

```

The actuator is an additional hardware component included in the gr-doa oot module. This robotic arm platform receives information about the transmitter through a serial USB connection, allowing it to track and follow the transmitter's location.
Required Hardware:
* BBC Micro:Bit 
* [Waveshare 4-DOF Metal Robot Arm Kit for Micro:bit](https://www.waveshare.com/product/micro-bit-catalog/robot-arm-for-micro-bit.htm)
> Alternatively, you may use another platform to control the servo motors.
* A webcam that can be connected to the PC via USB

When assembling the Waveshare 4-DOF Metal Robot Arm, ensure that the servo is positioned to operate exclusively within the horizontal plane.

The [microbit](https://github.com/EttusResearch/gr-doa/tree/main/microbit) folder contains the following files:
1. [microbit_makecode_with_ID.hex](https://github.com/EttusResearch/gr-doa/blob/main/microbit/microbit_makecode_with_ID.hex)
2. [microbit_makecode_with_ID.py](https://github.com/EttusResearch/gr-doa/blob/main/microbit/microbit_makecode_with_ID.py)
3. [servo_controller](https://github.com/EttusResearch/gr-doa/blob/main/microbit/servo_controller.py)

Files 1 and 2 contain the firmware for the Micro:bit.
To use the code:
Simply drag and drop the .hex file onto your Micro:bit device. The Device can be found in the file explorer as an external drive. 
To modify the code:
Open the .hex file in the [Micro:bit MakeCode editor](https://makecode.microbit.org/#).
The servo control functionality uses the [pxt-Servo](https://github.com/waveshare/pxt-Servo) library, which you can explore or adapt to your platform. <br>
File 3 is a Python script for controlling the servos via serial communication. This is mainly for debugging and testing

This setup enables you to control the robot arm actuators using the Micro:bit and the provided code. To use it, connect the arm to the float output of the flowgraph as shown in Figure 4. Be sure to adapt the serial port settings to match your operating system. Once the flowgraph is initiated, the actuator will begin to move and track the DoA estimation.
<br/>

<img alt="Serial connection in GNU Radio"
     src="https://github.com/user-attachments/assets/21af3e63-4fdd-4ce6-ba96-f2000f5777a1"
     width="100%"
     style="height:auto;" />
<br/>
Figure 12: Serial connection in GNU Radio
<br/>



<img alt="Actuator with camera"
     src="https://github.com/user-attachments/assets/6a5856e5-799e-479f-9e09-17391459157b"
     width="100%"
     style="height:auto;" />
Figure 13: Actuator with camera


To further enhance the functionality, you can run the [video_overlay_streamer.py](https://github.com/EttusResearch/gr-doa/blob/main/python/doa/video_overlay_streamer.py) script, found in the `python/doa directory`, in a separate terminal window. This allows you to attach a camera to the actuator, enabling the camera to physically follow the transmitter as the robotic arm moves. By integrating a visual perspective, you gain real-time visual tracking of the transmitter, providing a comprehensive view of the environment.
## Conclusion
This page summarized the step-by-step process involved in calibrating a USRP X440 for constant relative phase offsets using the GNU Radio flowgraphs provided. As a follow-up, detailed steps for direction of arrival estimation, an application that fundamentally depends on accurate phase offset calibration across the receive streams have been provided. 

## References
1. [Synchronization and MIMO Capability with USRP Devices](https://kb.ettus.com/Synchronization_and_MIMO_Capability_with_USRP_Devices)