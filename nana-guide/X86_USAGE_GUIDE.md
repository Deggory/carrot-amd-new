# carrotpilot X86 Platform User Guide

This guide provides a detailed overview of how to use the carrotpilot project on X86 processors—such as the Ryzen 7 4700U—covering system requirements, installation steps, configuration procedures, hardware compatibility, testing methods, and troubleshooting.

## 1. Project Overview

carrotpilot is a fork of the openpilot advanced driver-assistance system, supporting a variety of hardware platforms, including:
- larch64: ARM64 architecture specific to comma devices
- aarch64: General-purpose ARM64 architecture
- **x86_64: X86 architecture** (including the Ryzen processor series)
- Darwin: macOS ARM64 architecture

The project utilizes a Hardware Abstraction Layer (HAL) to manage the differences between various hardware platforms; the X86 platform is identified as a "PC" environment.
### 1.1 Project Architecture

carrotpilot employs a modular design; its main components include:
- **Hardware Abstraction Layer (HAL)**: Unifies interfaces across different hardware platforms, allowing higher-level code to remain independent of underlying hardware details.
- **Core Modules**: `modeld` (model inference), `ui` (user interface), `controls` (control module), `camerad` (camera processing), etc.
- **Communication Mechanism**: Utilizes ZMQ (ZeroMQ) for inter-process communication (on the X86 platform).
- **Build System**: Uses SCons for cross-platform building.

### 1.2 X86 Support Features

The X86 platform features the following characteristics:
- Automatic architecture detection; no manual configuration required.
- Disablement of certain processes specific to comma devices.
- Use of ZMQ to replace `msgq` for inter-process communication.
- Support for USB cameras as the visual input source.
- Support for OpenCL acceleration for AI model inference.

## 2. System Requirements

### 2.1 Hardware Requirements
- **Processor**: Ryzen 7 4700U (8 cores, 16 threads) or another modern X86 processor (8 cores or more recommended; must support the AVX2 instruction set).
- **Memory**: At least 8GB RAM (16GB or more recommended for AI model inference and multi-process handling).
- **Storage**: At least 100GB of available space (SSD recommended for fast model loading and video data processing).
- **Graphics Card**: An OpenCL-capable GPU.
- The integrated Radeon Vega 7 (7 CUs, 1400MHz) found in the Ryzen 7 4700U meets the basic requirements.
- Discrete graphics cards—such as the AMD Radeon RX series or NVIDIA GTX series—can provide superior performance.
- **Camera**: A USB camera or other compatible camera device.
- Resolution: At least 1080p (1920x1080) recommended, at 30fps or higher.
- Field of View (FOV): Horizontal > 70°, Vertical > 50°.
- Interface: USB 2.0 or USB 3.0.
- **Network**: A stable network connection (for updates and data uploads).

### 2.2 Software Requirements
- **Operating System**: Ubuntu 24.04 LTS (Recommended) or another compatible Linux distribution
- Kernel version: 5.15 or higher
- **Python**: Version 3.10 or higher
- **OpenCL**: Supported OpenCL drivers
- For AMD GPUs: ROCm drivers (Recommended version: 6.2 or higher)
- For NVIDIA GPUs: CUDA Toolkit with OpenCL support
- **Compiler**: Clang 14 or higher (The project uses Clang by default)
- **Build Tool**: SCons 4.0 or higher
- **Dependency Management**: uv (The Python package manager used by the project)

## 3. Installation Steps
### 3.1 Clone Project Code

First, clone the `carrotpilot` project code and download the large files:

```bash
# Clone the project repository
git clone https://github.com/carrotpilot-community/carrotpilot.git
# Enter the project directory
cd carrotpilot
# Download large files (models and assets)
git lfs pull
```

### 3.2 Install System Dependencies

Run the script provided by the project to install Ubuntu system dependencies:

```bash
sudo ./tools/install_ubuntu_dependencies.sh
```

This script will automatically install the following dependencies:
- **Basic Development Tools:** clang, build-essential, git, git-lfs, etc.
- **Build Tools:** capnproto, libcapnp-dev, etc.
- **Multimedia Processing Libraries:** ffmpeg and its development libraries
- **Graphics and Vision Libraries:** libglfw3-dev, libgles2-mesa-dev, etc.
- **Communication Libraries:** libzmq3-dev (for inter-process communication)
- **Filesystem Libraries:** libxattr1-dev (for the `xattr` Python module, enabling extended file attribute functionality)
- **OpenCL-related Libraries:** opencl-headers, ocl-icd-opencl-dev, etc.

### 3.3 Install Python Dependencies

The project uses the `uv` package manager to manage Python dependencies and automatically create a virtual environment; all dependencies are defined in the `pyproject.toml` file. The launch script automatically handles dependency updates:

```bash
# Automatically update dependencies upon launch (Recommended method)
./launch_openpilot.sh
```

Alternatively, update manually:

```bash
# Update dependencies using uv sync
uv sync --frozen --all-extras
```

**Dependency Management Notes**:
- The launch script `launch_chffrplus.sh` automatically checks for and installs the `uv` package manager.
- Use `uv sync --frozen --all-extras` to install all Python dependencies defined in `pyproject.toml`.
- Ensure that dependency versions are compatible with the project to avoid version conflicts.
- If the `.env` file does not exist, the launch script will automatically create it and set default environment variables.
- Essential configurations—such as ZMQ and USE_WEBCAM—are enabled by default.
- The correct `PYTHONPATH` is set to ensure that modules can be imported correctly.

**Note**: This project no longer uses manual `pip install` commands to install dependencies; all dependencies should now be managed via `pyproject.toml` and `uv sync`. ### 3.4 Installing OpenCL Drivers

#### For AMD Processors (e.g., Ryzen 7 4700U):

Follow the installation steps for the ROCm software stack provided by AMD:

**Step 1: System Update and Basic Preparation**

First, ensure that your system kernel and software packages are up to date:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install wget gnupg2 shell-checker clinfo -y
```

**Step 2: Install the AMD GPU Core Driver (amdgpu)**

Ubuntu 24.04 comes with the open-source `amdgpu` kernel driver by default; however, we need to ensure that the necessary firmware is installed:

```bash
sudo apt install libdrm-dev libudev-dev -y
```

**Step 3: Install the ROCm Software Stack (Core Step)**

AMD now officially provides repositories specifically for Ubuntu 24.04 (Noble Numbat):

1. Add the AMD ROCm repository key:

```bash
sudo mkdir --parents /etc/apt/keyrings
wget -qO- https://repo.radeon.com/rocm/rocm.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/rocm.gpg
```

2. Add the ROCm software source (using ROCm 6.2 as an example here, as it is the current stable version):

```bash
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] https://repo.radeon.com/rocm/apt/6.2 noble main" | sudo tee /etc/apt/sources.list.d/rocm.list
```

3. Configure priority (to prevent conflicts with default Ubuntu libraries):

```bash
echo -e 'Package: *\nPin: release o=repo.radeon.com\nPin-Priority: 600' | sudo tee /etc/apt/preferences.d/rocm-pin-600
```

4. Install the OpenCL runtime:

```bash
sudo apt update
sudo apt install rocm-opencl-runtime rocm-hip-runtime -y
```

**Step 4: Configure User Permissions**

To enable standard users to access the graphics hardware for computation without needing `sudo`, you must add yourself to the `video` and `render` groups:

```bash
sudo usermod -aG video $USER
sudo usermod -aG render $USER
```

**Note: After completing this step, you must restart your computer or log out and log back in for the permissions to take effect.**

**Step 5: Set Environment Variables**

To ensure that the system and openpilot can locate ROCm's OpenCL libraries, you need to set the following environment variables:

```bash
# Open ~/.bashrc
nano ~/.bashrc
```

Add the following lines to the end of the file:

```bash
export PATH=$PATH:/opt/rocm/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/rocm/lib
# For integrated graphics (APUs), it is sometimes necessary to explicitly specify the architecture version to run OpenCL.
export HSA_OVERRIDE_GFX_VERSION=9.0.0
```

Save, exit, and refresh the configuration:

```bash
source ~/.bashrc
```

**Step 6: Verify OpenCL Installation**

Run the following command to check if OpenCL correctly detects your Radeon Graphics:

```bash
clinfo
```

**Success Indicator:** You should see `Platform Name: AMD Accelerated Parallel Processing` and `Device Name: AMD Radeon Graphics` in the output.

If `Number of platforms` is 0, it indicates that the driver failed to load correctly. #### For NVIDIA Graphics Cards:

**Step 1: System Updates and Basic Preparation**

First, ensure that your system kernel and software packages are up to date:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install wget gnupg2 clinfo -y
```

**Step 2: Install NVIDIA Drivers**

Use Ubuntu's graphics drivers PPA to install the latest NVIDIA drivers:

```bash
# Add the NVIDIA graphics drivers PPA
sudo add-apt-repository ppa:graphics-drivers/ppa -y
sudo apt update

# View available NVIDIA driver versions
sudo ubuntu-drivers devices

# Install the recommended NVIDIA driver (or a specific version)
sudo ubuntu-drivers install
# Alternatively, install a specific version—for example:
# sudo apt install nvidia-driver-550 -y
```

**Step 3: Install the CUDA Toolkit and OpenCL**

NVIDIA's CUDA Toolkit includes OpenCL support:

```bash
# Download and install the CUDA Toolkit (using version 12.5 as an example)
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update

sudo apt install cuda-toolkit-12-5 -y
```

**Step 4: Install the NVIDIA OpenCL ICD**

```bash
sudo apt install nvidia-opencl-icd nvidia-opencl-dev -y
```

**Step 5: Set Environment Variables**

To ensure that the system and openpilot can locate the CUDA and OpenCL libraries, you need to set the appropriate environment variables:

```bash
# Open ~/.bashrc
nano ~/.bashrc
```

Add the following lines to the end of the file:

```bash
export PATH=$PATH:/usr/local/cuda/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64
```

Save, exit, and refresh the configuration:

```bash
source ~/.bashrc
```

**Step 6: Verify the NVIDIA Driver and OpenCL Installation**

```bash
# Check NVIDIA driver status
nvidia-smi

# Check OpenCL installation
clinfo
```

**Success Indicators**:
- The `nvidia-smi` command should display NVIDIA graphics card information and the driver version.
- The `clinfo` command should display `Platform Name: NVIDIA CUDA` and the corresponding NVIDIA graphics card device.

### 3.5 Building the Project

Use SCons to build the project. During project compilation, the architecture is automatically detected, and default configurations are applied:

```bash
# Build the project (accelerated using all CPU cores)
scons -j$(nproc)
```

#### Customizing Model Compilation Parameters

For integrated graphics cards—such as the AMD Ryzen 7 4700U—it is recommended to set the following environment variables:

```bash
# Set model compilation parameters (specifically for the AMD Renoir architecture)
export TG_COMPILE_FLAGS="DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0"
export TG_COMPILE_FLAGS_BIG="DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0"

# Build the project
scons -j$(nproc)
```

**Explanation of Common Compilation Parameters:**

| Parameter                 | Description                               | Example Values ​​         |
|---------------------------|-------------------------------------------|-------------------------|
| DEV                       | Specifies the device type                   | CL, CUDA, AMD, CPU      |
| IMAGE                     | Image processing mode                     | 0, 1, 2                 |
| HSA_OVERRIDE_GFX_VERSION  | AMD GPU architecture override             | 9.0.0 (for Vega architecture) |
| NOLOCALS                  | Whether to use local variable optimization  | 0, 1                    |
| FLOAT16                   | Whether to use half-precision floating-point numbers | 0, 1                    |
| JIT_BATCH_SIZE            | JIT batch size                            | 0, 1, 2                 |

**Note:**
1. The project automatically detects the architecture (X86_64) and builds the corresponding version.
2. The build process may take anywhere from a few minutes to several tens of minutes, depending on hardware performance.
3. Model compilation parameters affect the model compilation process, not the project build process itself.
4. Different devices may require different compilation parameters; it is recommended to adjust them according to your specific hardware configuration.

**Configuring Compilation Parameters via a `.env` File:**

It is recommended to set compilation parameters within a `.env` file so that they are automatically applied every time the project is launched:

```bash
export DEV=CL
export IMAGE=0
export TG_COMPILE_FLAGS="DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0"
export
``` TG_COMPILE_FLAGS_BIG="DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0"
```

### 3.6 Verifying the Installation

Once the build is complete, verify that the project runs correctly:

```bash
# Check for the presence of key binaries
ls -la system/loggerd/loggerd system/camerad/camerad

# Check if Python modules are available
python -c "import cereal.messaging; print('Cereal messaging module loaded successfully')"
```

If the commands above execute without errors, the installation was successful!

## 4. Configuration and Execution

### 4.1 Environment Configuration

The startup script `launch_chffrplus.sh` automatically manages the environment configuration:
- If the `.env` file does not exist, it is automatically created, and default environment variables are set.
- If the `.env` file already exists, the existing configuration is automatically loaded.
- Essential settings—such as ZMQ and USE_WEBCAM—are enabled by default.
- The necessary directory structure is created automatically.

**Recommended `.env` Configuration Example:**
```bash
# Use ZMQ to replace msgq on PC (Required for x86 platforms)
export ZMQ=1

# Set Python path
export PYTHONPATH=$(pwd)

# Enable USB webcam support
export USE_WEBCAM=1

# Camera device configuration
export ROAD_CAM=0              # Road-facing camera (/dev/video0)
export DRIVER_CAM=""           # Disable driver-facing camera
export WIDE_CAM=""             # Disable wide-angle camera

# OpenCL configuration (Use CL device for model inference)
export DEV=CL
export IMAGE=0

# Model compilation flags (Targeting AMD Renoir architecture)
export TG_COMPILE_FLAGS="DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0"
export TG_COMPILE_FLAGS_BIG="DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0"

# Logging configuration
export LOG_READABLE=1          # Human-readable log format

# Data storage directories
export PARAMS_ROOT=$(pwd)/data/params
export LOG_ROOT=$(pwd)/data/realdata
export SWAGLOG_ROOT=$(pwd)/data/log
```

**Using configuration scripts from `nana-guide`:**

For the AMD Ryzen 7 4700U, you can use the pre-configured script:

```bash
# Run the configuration script
bash nana-guide/setup_amd_r7_4700u_device_env.sh

# Apply the configuration
source .env
```
# carrotpilot will automatically detect and utilize available OpenCL devices, prioritizing GPU devices.
# If a GPU is unavailable, it will attempt to use the CPU for AI model inference.

# View available OpenCL devices (For debugging purposes)
# export OPENCL_SHOW_DEVICES=1

# Manually specify an OpenCL device (Optional; defaults to automatic selection)
# export OPENCL_DEVICE=0

# Disable OpenCL (Force CPU usage)
# export DISABLE_OPENCL=1

# Tinygrad device configuration (Users must configure this manually based on their GPU type)
# For NVIDIA GPUs, this can be set to CUDA
# export DEV=CUDA

# Set UI scaling factor (Optional; adjust based on screen resolution)
# export SCALE=2

# Disable power-saving mode (Optional; improves performance)
# export POWER_SAVE=0

# Set number of CPU threads (Optional; adjust based on hardware)
# export OMP_NUM_THREADS=8
```

Once editing is complete, apply the environment variables:

```bash
source .env
```

### 4.2 Launching carrotpilot

**Method 1: Using the main launch script (Recommended)**

```bash
# Launch the main program
./launch_openpilot.sh
```

**Method 2: Using the launch script from `nana-guide`**

```bash
# Use the simplified launch script
bash nana-guide/start_carrotpilot.sh
```

The launch script automatically performs the following tasks:
- Checks for and installs the `uv` package manager
- Updates Python dependencies
- Creates the necessary directory structure
- Sets the default language configuration
- Launches the `manager` process, which in turn launches other necessary processes

**Core processes launched:**
- **modeld**: AI model inference process
- **ui**: User interface process
- **webcamerad**: USB camera processing process
- **loggerd**: Logging process
- **pandad**: PANDA device communication process
- **controls**: Control module process

### 4.3 Operating Modes

carrotpilot supports several operating modes:

#### Normal Mode (Default)
```bash
./launch_openpilot.sh
```

#### Simulation Mode (No vehicle connection)
```bash
export NOTCAR=1
./launch_openpilot.sh
```

#### Lite Mode (Disables certain features to improve performance)
```bash
export LITE=1
./launch_openpilot.sh
```

### 4.4 Stopping carrotpilot

To stop carrotpilot, you can use the following methods:

```bash
# Method 1: Use Ctrl+C (in the terminal where carrotpilot was launched)
# Method 2: Kill all related processes
sudo pkill -f "python.*openpilot" && sudo pkill -f "modeld" && sudo pkill -f "loggerd"
```

### 4.5 Startup Log Explanation

The following key information is displayed during startup:

```bash
# Automatically detecting PC environment
Detected PC environment, applying PC-specific configuration...

# Updating dependencies
updating dependencies with uv sync...

# Compiling models (during first startup or model updates)
Compiling driving_vision with flags: DEV=CL IMAGE=0 HSA_OVERRIDE_GFX_VERSION=9.0.0

# List of startup processes
encoderd logmessaged webcamerad logcatd proclogd modeld ui locationd ...
```

**Successful Startup Indicators:**
- The message "models loaded" indicates that the models have loaded successfully.
- The message "connected main cam" indicates that the camera has connected successfully.
- The display of all core process names indicates that the system is operating normally.

**4.6 System Directory Configuration**

In a PC environment, the directory structure of carrotpilot differs from that of the device environment. The system employs a flexible directory configuration mechanism, allowing for customization via environment variables. #### 4.6.1 Directory Configuration Priority

Carrotpilot uses the following priority order to determine directory locations (from highest to lowest):
1. **Environment variables defined in the `.env` file**
2. **Default values ​​set within the startup script**
3. **Default paths defined in the source code**

#### 4.6.2 Key Directory Descriptions

| Directory Type          | Environment Variable | Default Path (PC Environment) | Description                               |
|-------------------------|----------------------|-------------------------------|-------------------------------------------|
| Logs and Video Storage  | `LOG_ROOT`           | `$PWD/data/realdata`          | Stores driving logs and dashcam videos    |
| System Logs             | `SWAGLOG_ROOT`       | `$PWD/data/log`               | Stores system runtime logs                |
| Parameters Directory    | `PARAMS_ROOT`        | `$PWD/data/params`            | Stores system parameters and configurations |
| Persistent Storage      | -                    | `$HOME/.comma/persist`        | Stores persistent data                    |
| Download Cache          | `COMMA_CACHE`        | `/tmp/comma_download_cache`   | Stores downloaded models and resources    |

#### 4.6.3 Recommended Directory Structure

In a PC environment, it is recommended to place all data directories within the `data` folder located at the project root:

```bash
carrotpilot/
├── data/
│   ├── params/          # Parameters directory
│   │   └── d/           # Parameter subdirectory
│   ├── realdata/        # Logs and video storage
│   └── log/             # System logs
└── ...
```

#### 4.6.4 Configuring Directories via the .env File

Set directory paths within the `.env` file:

```bash
# Data storage directories
export PARAMS_ROOT="${PWD}/data/params"
export LOG_ROOT="${PWD}/data/realdata"
export SWAGLOG_ROOT="${PWD}/data/log"
```
#### 4.6.5 Automatic Directory Creation

The `launch_chffrplus.sh` script automatically creates the necessary directory structure:

```bash
# Automatically create the parameters directory and temporary directory
mkdir -p $PARAMS_ROOT/d /tmp/openpilot
```

## 5. Hardware Adaptation

### 5.1 Camera Configuration

Carrotpilot supports various camera types on the x86 platform, including:
- Standard USB cameras
- Network cameras (via RTSP streams)
- Professional driver-assistance cameras
- Built-in laptop cameras

#### 5.1.1 Camera Requirements

To achieve optimal performance, it is recommended to use a camera that meets the following requirements:
- **Resolution**: At least 1080p (1920x1080); 1440p or 4K is recommended.
- **Frame Rate**: 30fps or higher.
- **Field of View (FOV)**: Horizontal > 70°, Vertical > 50°.
- **Interface**: USB 2.0 or USB 3.0 (USB 3.0 is recommended for higher bandwidth).
- **Latency**: As low as possible (< 100ms).

#### 5.1.2 Viewing Available Cameras

Use the following commands to view the camera devices available on your system:

```bash
# View camera device files
echo /dev/video*

# Install and use the v4l2-ctl tool to view detailed information
sudo apt-get install -y v4l-utils
v4l2-ctl --list-devices

# View detailed parameters for a specific camera
v4l2-ctl -d /dev/video0 --list-formats-ext
```

#### 5.1.3 Configuring Cameras

On a PC, Carrotpilot uses the `webcamerad` process by default to handle USB camera input:

```bash
# Enable the use of USB cameras
export USE_WEBCAM=1

# Road camera device ID (Required; default is 0, corresponding to /dev/video0)
export ROAD_CAM=0

# Optional: Specify the driver camera device ID (Default is 2, corresponding to /dev/video2)
# export DRIVER_CAM=2

# # Optional: Specify the device ID for the wide-angle camera
# export WIDE_CAM=4

# Camera resolution and frame rate are automatically determined by the device; manual configuration is not required.
```

#### 5.1.4 Testing the Camera

Use the following commands to verify that the camera is functioning correctly:

```bash
# Use ffplay to preview the camera feed
ffplay /dev/video0

# Use OpenCV to test the camera
python -c "
import cv2
cap = cv2.VideoCapture(0)
if not cap.isOpened():
print('Unable to open camera')
else:
print('Camera opened successfully')
ret, frame = cap.read()
if ret:
print(f'Camera resolution: {frame.shape[1]}x{frame.shape[0]}')
cap.release()
"
```

### 5.1.5 Camera Parameter Configuration

For autonomous driving applications, appropriate camera parameter settings are critical to system performance. USB cameras typically require parameter adjustments to ensure that clear images are captured under varying lighting conditions. #### 5.1.5.1 Installing the v4l2-ctl Tool

First, install the `v4l-utils` package, which contains the `v4l2-ctl` tool:

```bash
sudo apt-get install -y v4l-utils
```

#### 5.1.5.2 Viewing Supported Camera Parameters

Use the following commands to view all adjustable parameters supported by the camera:

```bash
# List camera devices
v4l2-ctl --list-devices

# View detailed parameters for a specific camera
v4l2-ctl -d /dev/video0 --list-ctrls

# View supported formats and resolutions
v4l2-ctl -d /dev/video0 --list-formats-ext
```

#### 5.1.5.3 Adjusting Common Camera Parameters

##### Exposure Control
Exposure control is one of the most critical parameters in autonomous driving applications:

```bash
# Set to Auto Exposure mode (Recommended)
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_auto=1

# Manual Exposure mode (For advanced users)
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_auto=3
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_absolute=100

# View current exposure settings
v4l2-ctl -d /dev/video0 --get-ctrl=exposure_auto,exposure_absolute
```

##### White Balance Adjustment
White balance ensures color accuracy:

```bash
# Auto White Balance (Recommended)
v4l2-ctl -d /dev/video0 --set-ctrl=white_balance_temperature_auto=1

# Manual White Balance (For specific lighting conditions)
v4l2-ctl -d /dev/video0 --set-ctrl=white_balance_temperature_auto=0
v4l2-ctl -d /dev/video0 --set-ctrl=white_balance_temperature=4000

# View current white balance settings
v4l2-ctl -d /dev/video0 --get-ctrl=white_balance_temperature_auto,white_balance_temperature
```

##### Brightness and Contrast
Optimizing Image Quality:

```bash
# Adjust brightness (range typically 0-255)
v4l2-ctl -d /dev/video0 --set-ctrl=brightness=128

# Adjust contrast (range typically 0-255)
v4l2-ctl -d /dev/video0 --set-ctrl=contrast=128

# Adjust saturation
v4l2-ctl -d /dev/video0 --set-ctrl=saturation=64

# Adjust sharpness
v4l2-ctl -d /dev/video0 --set-ctrl=sharpness=25
```

##### Resolution and Frame Rate Settings
Setting Appropriate Image Dimensions and Frame Rates:

```bash
# Set resolution (1080p recommended)
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=YUYV

# Set frame rate (30fps recommended)
v4l2-ctl -d /dev/video0 --set-ctrl=framerate=30/1

# View current format settings
v4l2-ctl -d /dev/video0 --get-fmt-video
```

#### 5.1.5.4 Recommended Parameters for Autonomous Driving

Based on the specific requirements of autonomous driving applications, the following parameter configurations are recommended:

##### Daytime Driving Configuration
```bash
# Daytime driving parameter settings
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_auto=1        # Auto Exposure
v4l2-ctl -d /dev/video0 --set-ctrl=white_balance_temperature_auto=1  # Auto White Balance
v4l2-ctl -d /dev/video0 --set-ctrl=brightness=120         # Moderate brightness
v4l2-ctl -d /dev/video0 --set-ctrl=contrast=150           # Higher contrast
v4l2-ctl -d /dev/video0 --set-ctrl=saturation=70          # Medium saturation
v4l2-ctl -d /dev/video0 --set-ctrl=sharpness=30           # Medium sharpness
```
##### Night Driving Configuration
```bash
# Night driving parameter settings
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_auto=1        # Auto Exposure
v4l2-ctl -d /dev/video0 --set-ctrl=white_balance_temperature_auto=1  # Auto White Balance
v4l2-ctl -d /dev/video0 --set-ctrl=brightness=150         # Higher Brightness
v4l2-ctl -d /dev/video0 --set-ctrl=contrast=120           # Medium Contrast
v4l2-ctl -d /dev/video0 --set-ctrl=saturation=50          # Lower Saturation
v4l2-ctl -d /dev/video0 --set-ctrl=sharpness=20           # Lower Sharpness
```

#### 5.1.5.5 Automatically Setting Parameters in the carrotpilot Startup Script

You can add automatic camera parameter settings to `launch_chffrplus.sh`:

```bash
# Add camera parameter adjustments after USE_WEBCAM=1
if [ ! -f /AGNOS ]; then
export USE_WEBCAM=1

# Wait for the camera device to be ready
sleep 2

# Camera parameter adjustments (with error handling to prevent startup failure)
v4l2-ctl -d /dev/video0 --set-ctrl=exposure_auto=1 2>/dev/null || echo "Exposure setting failed; using default value."
v4l2-ctl -d /dev/video0 --set-ctrl=white_balance_temperature_auto=1 2>/dev/null || echo "White balance setting failed; using default value."
v4l2-ctl -d /dev/video0 --set-ctrl=brightness=128 2>/dev/null || echo "Brightness setting failed; using default value."
v4l2-ctl -d /dev/video0 --set-ctrl=contrast=128 2>/dev/null || echo "Contrast setting failed; using default value."

# # Set resolution (if supported by the camera)
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=YUYV 2>/dev/null || echo "Resolution setting failed; using default values."
fi
```

#### 5.1.5.6 Considerations for Parameter Tuning

1. **Compatibility Testing:** Different cameras may support different parameters; it is recommended to test all available parameters first.
2. **Environmental Adaptability:** Adjust parameters according to the actual driving environment (daytime, nighttime, or tunnels).
3. **Performance Balance:** High resolutions and high frame rates increase computational load; it is necessary to balance these performance requirements.
4. **Prioritizing Stability:** For autonomous driving applications, image stability and reliability take precedence.

#### 5.1.5.7 Debugging and Troubleshooting

If issues arise during camera parameter tuning, the following commands can be used for debugging:

```bash
# View all supported parameters and their current values
v4l2-ctl -d /dev/video0 --list-ctrls-menus

# Reset all parameters to their default values
v4l2-ctl -d /dev/video0 --all

# Test the camera feed
ffplay /dev/video0

# Verify if parameter settings have taken effect
v4l2-ctl -d /dev/video0 --get-ctrl=exposure_auto,white_balance_temperature_auto,brightness,contrast
```

### 5.2 Sensor Configuration

On PC platforms, the `sensord` process does not start by default, as PCs typically lack the built-in sensors—such as IMUs (Inertial Measurement Units) and GPS—required for autonomous driving. #### 5.2.1 Understanding Sensor Support

Inspect the `sensord` configuration to identify the supported sensor types:

```bash
# View the sensor configuration file
cat system/sensord/sensord.py
```

#### 5.2.2 Connecting External Sensors

If you need to connect external sensors (such as a USB GPS, IMU module, etc.), you can:

1. **Enable the `sensord` process**:
```bash
# Modify process_config.py to set the 'enabled' parameter for sensord to True
sed -i 's/enabled=not PC/enabled=True/' system/manager/process_config.py
```

2. **Install sensor drivers**:
- For a USB GPS: Install `gpsd` and `gpsd-clients`.
```bash
sudo apt-get install -y gpsd gpsd-clients
```
- For an IMU module: Install the appropriate drivers corresponding to the specific model.

3. **Configure sensor connections**:
- Modify the `sensord` code to support the new sensor.
- Configure the device path and parameters for the sensor.

#### 5.2.3 Simulating Sensor Data (Optional)

In the absence of actual sensors, you can use simulated data:

```bash
# Set the simulated sensor mode
export SIMULATE_SENSORS=1
```

This instructs the system to use simulated data (for IMU, GPS, etc.) for testing purposes.

### 5.3 PANDA Device Configuration

PANDA is the core hardware component of the carrotpilot system; it is responsible for communicating with the vehicle's CAN bus, receiving vehicle status information, and transmitting control commands. The following is a detailed analysis of PANDA devices:

#### 5.3.1 Supported PANDA Device Types

In the current code branch, the following PANDA device types are defined (defined in `cereal/log.capnp`):

| Device Type | Description | Support Status |
|-------------|-------------|----------------|
| unknown     | Unknown Device | Not Supported |
| whitePanda  | White PANDA | Not Supported (Legacy Device) |
| greyPanda   | Grey PANDA | Not Supported (Legacy Device) |
| blackPanda  | Black PANDA | Not Supported (Legacy Device) |
| pedal       | Pedal Device | Not Supported |
| uno         | 1st Generation Device | Not Supported |
| dos         | 2nd Generation Device | Not Supported |
| redPanda    | Red PANDA | Supported |
| redPandaV2  | Red PANDA V2 | Supported |
| tres        | 3rd Generation Device | Supported |
| cuatro      | 4th Generation Device | Supported |

#### 5.3.2 Actual Support Status in the Current Branch

Although 11 PANDA device types are defined in the code, in the current branch, only devices based on the H7 chip are actually supported:

```python
# panda/python/__init__.py
H7_DEVICES = [HW_TYPE_RED_PANDA, HW_TYPE_TRES, HW_TYPE_CUATRO]
SUPPORTED_DEVICES = H7_DEVICES
```

The specific supported devices are:
- redPanda
- tres
- cuatro

These devices utilize the STM32H7 series chips, offering higher performance and a richer feature set. #### 5.3.3 Legacy Device Support Status

Legacy devices (devices not utilizing the H7 chip—such as whitePanda, greyPanda, blackPanda, etc.) are no longer supported in the current branch. The primary limitations include:

1. **Connection Restrictions**: Attempting to connect a Legacy device will result in an error being raised within the `get_mcu_type()` method:
```python
def get_mcu_type(self) -> McuType:
hw_type = self.get_type()
if hw_type in Panda.H7_DEVICES:
return McuType.H7
raise ValueError(f"unknown HW type: {hw_type}")
```

2. **Firmware Update Restrictions**: Firmware updates for Legacy devices are prohibited:
```python
def flash(self, fn=None, code=None, reconnect=True):
# ...
hw_type = self.get_type()
if hw_type not in self.SUPPORTED_DEVICES:
raise RuntimeError(f"HW type {hw_type.hex()} is deprecated and can no longer be flashed.")
```

#### 5.3.4 Usage Considerations for PANDA Devices

1. **Device Identification**: The system automatically identifies the type of connected PANDA device and verifies whether it is included in the list of supported devices.
2. **Firmware Version**: Ensure that the PANDA firmware version in use is compatible with the current code branch.
3. **Connection Method**: On x86 platforms, PANDA devices are typically connected via a USB interface.
4. **Driver Requirements**: Ensure that the necessary USB drivers are installed on the system to support PANDA devices. #### 5.3.5 Viewing PANDA Device Information

Use the following command to view information about a connected PANDA device:

```bash
# View PANDA device details
python -c "from panda import Panda; p = Panda(); print('Device type:', p.get_type()); print('Firmware version:', p.get_version()); p.close()"
```

#### 5.3.6 Troubleshooting

If you encounter connection issues with the PANDA device:

1. Check if the device is a supported H7 device type.
2. Verify that the USB connection is stable.
3. Check if the device firmware requires an update (supported for H7 devices only).
4. Check the system logs for detailed error information.

## 6. Project Architecture and X86 Support

### 6.1 Hardware Abstraction Layer (HAL)

Carrotpilot achieves cross-platform compatibility through a Hardware Abstraction Layer (HAL), allowing higher-level code to operate without needing to concern itself with underlying hardware details. The HAL provides a unified set of hardware interfaces; different platforms implement these interfaces to provide their specific hardware functionalities.

#### 6.1.1 Hardware Abstraction Layer Architecture

- **HardwareBase**: The base class for all hardware platforms, defining unified hardware interfaces—including methods for retrieving device information, power management, network details, etc.
- **Pc**: The concrete implementation class for the X86 platform, handling hardware functionalities and constraints specific to PCs.
- **Tici**: The implementation class for comma devices, handling hardware functionalities specific to comma hardware.

#### 6.1.2 Platform Detection Mechanism

The system employs various methods to detect the current operating environment, ensuring that the correct hardware implementation is selected:

```python
# system/hardware/__init__.py
import os
from typing import cast
from openpilot.system.hardware.base import HardwareBase
from openpilot.system.hardware.tici.hardware import Tici
from openpilot.system.hardware.pc.hardware import Pc

# Detect if the device is a comma device (the /TICI file exists only on comma devices)
TICI = os.path
The HAL design enables easy hardware support expansion on the x86 platform:
1. You can inherit from the `Pc` class to add new hardware functionalities.
2. You can modify existing methods to support specific hardware configurations.
3. You can adjust hardware behavior via environment variables or configuration files.

For example, if you need to add support for a specific USB GPS module, you can extend the `get_network_info` method within the `Pc` class.

### 6.2 Process Management

CarrotPilot utilizes a process manager (`managerd`) to launch, monitor, and manage all system processes. The process configurations for various platforms are defined in `system/manager/process_config.py`, ensuring that only the necessary processes are executed on the x86 platform. #### 6.2.1 Process Configuration Principles

Process configuration adheres to the following principles:
- **Platform Adaptation**: Enable or disable specific processes based on the hardware and functional limitations of different platforms.
- **Resource Optimization**: Disable unnecessary processes on PCs to reduce resource consumption.
- **Functional Integrity**: Ensure that core functionalities (such as model inference and the user interface) remain consistently available.
- **Flexibility**: Allow for the adjustment of process configurations via environment variables and configuration files.

#### 6.2.2 Detailed Explanation of Processes Disabled on the X86 Platform

The following processes are disabled by default on PCs:

| Process Name | Functional Description | Reason for Disabling |
|--------------|------------------------------------|-----------------------------------------------------------------|
| `sensord`    | Sensor data collection and processing | PCs typically lack built-in sensors such as IMUs or GPS modules. |
| `tombstoned` | Crash report generation and processing | A feature specific to comma devices; PCs utilize alternative crash reporting mechanisms. |
| `updated`    | OTA system updates                   | A feature specific to comma devices; PCs utilize alternative update methods. |
| `timed`      | Time synchronization service         | PCs utilize the operating system's native time synchronization mechanism. |
| `qcomgpsd`   | Qualcomm GPS module processing       | Designed for the dedicated GPS modules found in comma devices. |
| `ubloxd`     | u-blox GPS module processing         | Designed for the dedicated GPS modules found in comma devices. |
| `pigeond`    | Advanced GPS feature processing      | A feature specific to comma devices. |
| `micd`       | Microphone audio processing          | Typically unnecessary; can be disabled via LITE mode. |

#### 6.2.3 Core Processes Enabled on the X86 Platform

The following core processes remain consistently enabled on PCs:

| Process Name | Functional Description                       | Importance |
|--------------|----------------------------------------------|------------|
| `managerd`   | Process manager; responsible for launching and monitoring other processes. | Core       |
| `modeld`     | AI model inference process; handles visual and perception data. | Core       |
| `ui`         | User interface process; displays driving assistance information. | Core       |
| `loggerd`    | Logging process; saves system and driving data. | Core       |
| `logmessaged`| Log message processing and distribution.       | Core       | `hardwared` | Hardware management process; handles hardware-related functions | Core |
| `webcamerad` | USB camera data processing (when USE_WEBCAM=1) | Optional |
| `camerad` | Dedicated camera data processing (when USE_WEBCAM=0) | Optional |

#### 6.2.4 Analysis of Process Configuration Examples

```python
# system/manager/process_config.py
from openpilot.system.hardware import PC, TICI

# Sensor process - Disabled on PC
PythonProcess("sensord", "system.sensord.sensord", only_onroad, enabled=not PC)

# Time synchronization process - Disabled on PC (uses system time)
PythonProcess("timed", "system.timed", always_run, enabled=not PC)

# Crash reporting process - Disabled on PC
PythonProcess("tombstoned", "system.tombstoned", always_run, enabled=not PC)

# System update process - Disabled on PC
PythonProcess("updated", "system.updated.updated", only_offroad, enabled=not PC)

# USB camera support - Enabled when USE_WEBCAM=1
PythonProcess("webcamerad", "tools.webcam.camerad", driverview, enabled=WEBCAM)

# Dedicated camera support - Enabled when USE_WEBCAM=0
NativeProcess("camerad", "system/camerad", ["./camerad"], driverview, enabled=not WEBCAM)

# Model inference process - Always enabled
PythonProcess("modeld", "selfdrive.modeld.modeld", only_onroad)

# User interface process - Always enabled
PythonProcess("ui", "selfdrive.ui.ui", always_run)
```

#### 6.2.5 Methods for Modifying Process Configuration

If you need to adjust the process configuration, you can:

1. **Temporarily modify environment variables**:
```bash
# Enable simulated sensor data
export SIMULATE_SENSORS=1

# Enable USB camera support
export USE_WEBCAM=1
```

2. **Permanently Modify Configuration Files**:
```bash
# Edit the process configuration file
nano system/manager/process_config.py

# Enable a specific process (e.g., sensord)
PythonProcess("sensord", "system.sensord.sensord", only_onroad, enabled=True)
```

3. **Control via Command-Line Arguments**:
```bash
# Use Lite Mode (disables certain features)
export LITE=1
```

#### 6.2.6 Process Status Monitoring

On a PC, you can use the following commands to monitor process status:

```bash
# View all carrotpilot processes
ps aux | grep -E "python.*openpilot|modeld|loggerd|camerad"

# View process logs
ls -la /tmp/openpilot/*.log

tail -f /tmp/openpilot/manager.log
```

#### 6.2.7 Custom Process Configuration

For advanced users, custom process configurations can be created:

1. **Create a Custom Configuration File**:
```bash
cp system/manager/process_config.py system/manager/process_config_custom.py
```

2. **Modify the Configuration**:
```python
# Add a custom process
PythonProcess("my_custom_process", "my_custom.module", always_run)
```

3. **Use the Custom Configuration**:
```bash
export PROCESS_CONFIG="system/manager/process_config_custom.py"
```

This flexibility allows users to tailor system functionality and resource usage according to their specific needs.

### 6.3 UI Adaptation

The UI module includes specific handling for the PC platform:
- **Mouse Support**: Handles mouse events (clicks, drags, etc.)
- **Windowed Mode**: Runs in a windowed mode on PC, rather than full-screen
- **Keyboard Input**: Supports keyboard shortcuts and text input
- **Resolution Adaptation**: Automatically adapts to different screen resolutions
- **Scaling Support**: UI scaling can be adjusted via the `SCALE` environment variable

### 6.4 Communication Mechanism

carrotpilot utilizes Inter-Process Communication (IPC) to coordinate its various modules. On the x86 Platform:

#### 6.4.1 ZMQ as a Replacement for msgq

- **Reason**: Support for `msgq` on Linux PCs is limited, whereas ZMQ offers broader cross-platform support.
- **Configuration**: Enable ZMQ via the `ZMQ=1` environment variable.
- **Advantages**: ZMQ provides more flexible communication patterns (Publish-Subscribe, Request-Reply, etc.).

#### 6.4.2 Architecture Detection

The project automatically detects the architecture during the build process:

```python
# SConstruct
import subprocess
import platform

# Detect architecture
arch = subprocess.check_output(["uname", "-m"], encoding='utf8').rstrip()
if platform.system() == "Darwin":
arch = "Darwin"
elif arch == "aarch64" and os.path.isfile('/TICI'):
arch = "larch64"

# Ensure architecture is supported
assert arch in [
"larch64",  # Linux TICI ARM64
"aarch64",  # Linux PC ARM64
"x86_64",   # Linux PC x64
"Darwin",   # macOS ARM64 (x86 not supported)
]
```

### 6.5 X86 Platform Limitations

Due to hardware differences, the x86 platform is subject to the following limitations:
- No built-in sensors (e.g., IMU, GPS).
- No cellular network support.
- No dedicated camera interfaces.
- Certain features specific to comma devices are unavailable.

## 7. Testing and Debugging

### 7.1 Running Tests

carrotpilot uses `pytest` for testing. Depending on the type and scope of the testing, different commands can be used:

#### 7.1.1 Running All Tests

```bash
# Run all Python tests
pytest -xvs
```

#### 7.1.2 Running Tests for Specific Modules

```bash
# Run tests for the common module
pytest -xvs common/tests/

# Run tests for the system module
pytest -xvs system/tests/

# Run hardware-related tests (applicable only to PC hardware adaptation testing)
pytest -xvs system/hardware/tests/

# Run tests for the manager module
pytest -xvs system/manager/test/

# Run tests for log messages
pytest -xvs system/tests/test_logmessaged.py
```

#### 7.1.3 Running Specific Test Cases

```bash
# Run a specific test class and method
pytest -xvs system/tests/test_logmessaged.py::TestLogmessaged::test_simple_log
```

#### 7.1.4 Notes on Running Tests

- `-x` argument: Stops execution after the first failed test.
- `-v` argument: Provides verbose output of test results.
- `-s` argument: Displays print statements generated during tests.
- When running on a PC, some hardware-related tests may fail; this is expected behavior, as a PC lacks certain hardware components.

### 7.2 Logging System

carrotpilot utilizes `swaglog` as its logging system, offering flexible methods for logging and viewing logs.

#### 7.2.1 Log Location

In a PC environment, carrotpilot employs a hierarchical structure for log storage:

- **进程临时日志**：存储在 `/tmp/openpilot/` 目录下，以进程名命名（如 `manager.log`、`modeld.log`）
- **Swaglog系统日志**：存储在 `~/.comma/log/` 目录下（对应 `Paths.swaglog_root()`）
- **主驾驶日志**：存储在 `~/.comma/media/0/realdata/` 目录下（对应 `Paths.log_root()`）
- **控制台输出**：可以通过环境变量 `LOGPRINT` 控制控制台日志级别

**路径说明**：
- `~/.comma/` 是PC环境下carrotpilot的主目录
- 可以通过 `LOG_ROOT` 环境变量自定义主驾驶日志的存储路径

#### 7.2.2 查看日志

```bash
# 查看所有carrotpilot进程日志
ls -la /tmp/openpilot/*.log

# 实时查看manager日志
tail -f /tmp/openpilot/manager.log

# 实时查看所有日志（使用multitail或tmux分割窗口）
multitail /tmp/openpilot/*.log

# 查看最新的swaglog系统日志文件
ls -la ~/.comma/log/swaglog.* | tail -n 5

# 实时查看swaglog系统日志
tail -f ~/.comma/log/swaglog.*

# 查看主驾驶日志目录
ls -la ~/.comma/media/0/realdata/
```

#### 7.2.3 日志管理机制

carrotpilot 使用两种主要的日志管理机制：

##### Swaglog系统日志管理
- **轮换策略**：
  - 时间间隔：每60秒自动创建新日志文件
  - 文件大小：单个文件最大256KB
  - 保留数量：默认保留2500个日志文件
- **文件命名**：采用序号递增命名（如 `swaglog.0000000001`、`swaglog.0000000002`）

##### 主驾驶日志管理
- **分段机制**：
  - 默认60秒一个日志段（可通过 `LOGGERD_SEGMENT_LENGTH` 环境变量修改）
  - 基于时间和摄像头状态的双重轮换机制
- **编码配置**：
  - PC环境使用 `BIG_BOX_LOSSLESS` 编码（无损压缩）
  - 支持高效的Cereal序列化格式

#### 7.2.4 环境变量配置

可以通过以下环境变量控制日志系统行为：

```bash
# 自定义主驾驶日志存储路径
export LOG_ROOT="/path/to/custom/logs"

# 控制控制台日志级别（debug/info/warning/error）
export LOGPRINT="debug"

# 测试模式下修改日志段长度（秒）
export LOGGERD_TEST=1
export LOGGERD_SEGMENT_LENGTH=30

# 为多实例部署添加路径前缀
export OPENPILOT_PREFIX="_instance1"
```

#### 7.2.5 控制日志级别

```bash
# 设置控制台日志级别为debug
export LOGPRINT=debug

# 设置控制台日志级别为info
export LOGPRINT=info

# 设置控制台日志级别为warning（默认）
export LOGPRINT=warning
```

### 7.3 调试工具和技巧

#### 7.3.1 内置调试工具

- **cabana**: 查看和分析CAN数据
  ```bash
  # 运行cabana
  ./tools/cabana/cabana.py
  ```

- **replay**: 回放驾驶日志
  ```bash
  # 回放日志
  ./tools/replay/replay.py <route-or-filename>
  ```

- **debug_console**: 调试控制台
  ```bash
  # 运行调试控制台
  ./tools/debug_console.py
  ```

#### 7.3.2 进程管理和监控

```bash
# 查看所有carrotpilot进程
ps aux | grep -E "python.*openpilot|modeld|loggerd|camerad|logmessaged"

# 使用htop监控进程资源使用情况
htop -p $(pgrep -d, -f "python.*openpilot|modeld|loggerd|camerad")

# 查看进程树
tree $(pgrep -d, -f "python.*openpilot|modeld|loggerd|camerad")
```

#### 7.3.3 网络和通信调试

```bash
# 查看ZMQ连接和端口
netstat -tulpn | grep python

# 使用zmq-tools查看ZMQ消息
# 安装zmq-tools: sudo apt-get install -y zmq-tools
zmq_sub tcp://127.0.0.1:5555
```

#### 7.3.4 调试Python代码

```bash
# 使用pdb调试特定模块
python -m pdb system/loggerd/loggerd.py

# 在代码中设置断点
# 在需要断点的地方添加：import pdb; pdb.set_trace()
```

#### 7.3.5 调试C++代码

```bash
# 使用gdb调试C++进程
gdb --args system/modeld/modeld

# 附加到运行中的进程
gdb -p $(pgrep modeld)
```

### 7.4 常见问题排查

#### 7.4.1 进程无法启动

```bash
# 检查进程日志
tail -f /tmp/openpilot/<process_name>.log

# 检查进程配置
cat system/manager/process_config.py | grep -A 5 "<process_name>"

# 手动启动进程以查看错误
python -m system.<module>.<process_name>
```

#### 7.4.2 摄像头无法工作

```bash
# 检查摄像头设备
ls -la /dev/video*

# 检查摄像头权限
sudo chmod 666 /dev/video0

# 使用ffplay测试摄像头
ffplay /dev/video0

# 检查摄像头进程日志
tail -f /tmp/openpilot/webcamerad.log  # 对于USB摄像头
tail -f /tmp/openpilot/camerad.log      # 对于专用摄像头
```

#### 7.4.3 OpenCL加速问题

```bash
# 检查OpenCL设备
clinfo

# 检查OpenCL驱动
lsmod | grep amdgpu  # 对于AMD GPU
lsmod | grep nvidia  # 对于NVIDIA GPU

# 设置OpenCL设备
# 查看可用设备
export OPENCL_SHOW_DEVICES=1
python -c "from openpilot.common.clutil import get_cl_device; get_cl_device()"

# 设置特定设备
export OPENCL_DEVICE=0
```

#### 7.4.4 性能问题

```bash
# 检查CPU和内存使用情况
top

# 检查GPU使用情况（对于AMD GPU）
rocm-smi

# 检查GPU使用情况（对于NVIDIA GPU）
nvidia-smi

# 调整线程数
export OMP_NUM_THREADS=8  # 根据CPU核心数调整

# 使用轻量级模式
export LITE=1
```

### 7.5 测试和调试最佳实践

1. **隔离测试环境**：使用独立的环境进行测试，避免影响生产环境
2. **逐步调试**：从简单的功能开始，逐步调试复杂功能
3. **记录问题**：详细记录测试过程中遇到的问题和解决方案
4. **使用日志**：合理使用日志记录关键信息，便于调试
5. **测试覆盖**：确保测试覆盖主要功能和边界情况
6. **性能监控**：在测试过程中监控系统资源使用情况

通过这些测试和调试方法，您可以更好地理解和解决在X86平台上使用carrotpilot时遇到的问题。

## 8. X86平台优化

### 8.1 性能优化

#### 8.1.1 OpenCL加速优化

**carrotpilot默认启用OpenCL加速**，系统会自动检测并使用可用的OpenCL设备进行AI模型推理。以下是OpenCL的默认配置逻辑：

**默认行为：**
- **自动设备检测**：carrotpilot启动时会自动扫描所有可用的OpenCL平台和设备
- **优先选择GPU**：系统优先选择GPU设备（`CL_DEVICE_TYPE_GPU`）进行AI模型推理
- **降级机制**：如果GPU不可用，会自动降级使用CPU设备（`CL_DEVICE_TYPE_CPU`）
- **错误处理**：如果找不到任何OpenCL设备，系统会报错并终止程序

**设备选择逻辑（common/clutil.cc）：**
```cpp
// OpenCL设备检测逻辑（common/clutil.cc）
cl_device_id cl_get_device_id(cl_device_type device_type) {
  cl_uint num_platforms = 0;
  CL_CHECK(clGetPlatformIDs(0, NULL, &num_platforms));
  std::unique_ptr<cl_platform_id[]> platform_ids = std::make_unique<cl_platform_id[]>(num_platforms);
  CL_CHECK(clGetPlatformIDs(num_platforms, &platform_ids[0], NULL));

  for (size_t i = 0; i < num_platforms; ++i) {
    LOGD("platform[%zu] CL_PLATFORM_NAME: %s", i, get_platform_info(platform_ids[i], CL_PLATFORM_NAME).c_str());

    // 获取第一个可用设备
    if (cl_device_id device_id = NULL; clGetDeviceIDs(platform_ids[i], device_type, 1, &device_id, NULL) == 0 && device_id) {
      cl_print_info(platform_ids[i], device_id);
      return device_id;
    }
  }
  LOGE("No valid openCL platform found");
  assert(0);
  return nullptr;
}
```

**验证OpenCL是否正常工作：**
```bash
# 检查系统OpenCL设备
clinfo

# 在carrotpilot中查看设备信息
python -c "from openpilot.common.clutil import get_cl_device; get_cl_device()"

# 查看OpenCL设备详细信息（调试用）
export OPENCL_SHOW_DEVICES=1
./launch_openpilot.sh
```

**优化建议：**

1. **选择合适的OpenCL设备类型**
   - 默认使用GPU设备，但可以根据需要切换到CPU或加速器
   - 对于集成显卡（如Ryzen 7 4700U的Vega 7），GPU通常提供最佳性能

2. **验证OpenCL设备**
   ```bash
   # 检查OpenCL设备
   clinfo

   # 监控GPU使用情况
   rocm-smi  # AMD显卡
   nvidia-smi  # NVIDIA显卡
   ```

3. **调整OpenCL构建参数**
   - OpenCL程序构建时可以设置优化参数
   - 示例：`cl_program_from_source(ctx, device_id, src, "-cl-fast-relaxed-math")`

4. **确保驱动兼容性**
   - 对于Ryzen 7 4700U，推荐使用AMD ROCm驱动6.2+版本
   - 定期更新驱动以获得性能提升

#### 8.1.2 CPU优化

1. **核心分配优化**
   ```bash
   # 根据CPU核心数调整线程数（Ryzen 7 4700U有8个核心）
   echo "export OMP_NUM_THREADS=8" >> .env

   # 设置进程优先级
   nice -n -10 ./launch_openpilot.sh
   ```

2. **CPU频率控制**
   ```bash
   # 对于Intel CPU
   cpupower frequency-set -g performance

   # 对于AMD CPU
   sudo apt-get install -y cpupowerutils
   cpupower frequency-set -g performance
   ```

3. **禁用不必要的CPU功能**
   ```bash
   # 禁用超线程（如果需要）
   echo "export DISABLE_HYPERTHREADING=1" >> .env
   ```

#### 8.1.3 内存优化

1. **内存分配优化**
   ```bash
   # 增加Python进程可用内存
   echo "export PYTHON_LIMITED_API=1" >> .env

   # 设置内存限制（可选）
   echo "export MEMORY_LIMIT=16GB" >> .env
   ```

2. **减少内存碎片**
   - 定期重启carrotpilot以释放内存
   - 关闭不必要的后台进程

3. **使用交换空间**
   ```bash
   # 检查交换空间
   free -h

   # 如果需要，增加交换空间
   sudo fallocate -l 8G /swapfile
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   ```

#### 8.1.4 存储优化

1. **使用SSD**
   - 确保carrotpilot安装在SSD上，以提高模型加载和数据读写速度

2. **优化临时文件位置**
   ```bash
   # 将临时文件目录指向SSD上的位置
   echo "export TMPDIR=/path/to/ssd/tmp" >> .env
   ```

3. **减少日志写入**
   ```bash
   # 降低日志级别以减少磁盘写入
   echo "export LOGPRINT=warning" >> .env
   ```

### 8.2 电源管理

1. **电源模式调整**
   ```bash
   # 禁用电源节省模式（提高性能）
   echo "export POWER_SAVE=0" >> .env

   # 或启用性能模式
   echo "export PERFORMANCE_MODE=1" >> .env
   ```

2. **温度监控与散热**
   ```bash
   # 监控CPU温度
   sensors

   # 监控GPU温度
   rocm-smi --showtemp  # AMD显卡
   nvidia-smi -q -d TEMPERATURE  # NVIDIA显卡
   ```

3. **笔记本电源优化**
   - 连接电源适配器以获得最佳性能
   - 使用高性能电源计划

### 8.3 显示设置

1. **分辨率和缩放优化**
   ```bash
   # 设置UI缩放比例
   echo "export SCALE=2" >> .env  # 高分辨率屏幕推荐2x缩放

   # 禁用全屏模式
   echo "export WINDOWED=1" >> .env
   ```

2. **图形渲染优化**
   - 确保显卡驱动支持OpenGL ES 3.0+
   - 对于集成显卡，启用硬件加速

### 8.4 网络优化

1. **减少网络延迟**
   - 使用有线网络连接（如果可能）
   - 关闭不必要的网络服务

2. **数据上传优化**
   ```bash
   # 限制数据上传速率
   echo "export UPLOAD_RATE_LIMIT=1000000" >> .env  # 1Mbps

   # 禁用自动数据上传
   echo "export DISABLE_UPLOAD=1" >> .env
   ```

### 8.5 轻量级模式

使用轻量级模式可以显著提高性能：

```bash
echo "export LITE=1" >> .env
```

轻量级模式会：
- 禁用部分非核心功能
- 减少内存使用
- 降低CPU负载

### 8.6 性能监控与分析

1. **实时性能监控**
   ```bash
   # 使用htop监控CPU和内存使用
   htop -p $(pgrep -d, -f "python.*openpilot|modeld|loggerd|camerad")

   # 监控GPU使用情况
   rocm-smi --showutilization  # AMD显卡
   nvidia-smi dmon  # NVIDIA显卡
   ```

2. **性能分析工具**
   ```bash
   # 使用perf分析CPU性能
   perf record -F 99 -p $(pgrep modeld) -- sleep 30
   perf report

   # 使用nvprof分析CUDA性能（NVIDIA）
   nvprof ./system/modeld/modeld
   ```

3. **日志分析**
   ```bash
   # 查看性能相关日志
   grep -i "performance" /tmp/openpilot/*.log
   grep -i "fps" /tmp/openpilot/modeld.log
   ```

通过以上优化措施，您可以在Ryzen 7 4700U等X86处理器上获得最佳的carrotpilot性能体验。

## 9. 常见问题解决

### 9.1 OpenCL相关错误

#### 9.1.1 找不到OpenCL设备

```bash
# 检查OpenCL设备
clinfo

# 如果没有输出或显示"No devices found"
# 1. 检查驱动是否正确安装
# 对于AMD Ryzen 7 4700U
apt-get install -y rocm-opencl rocm-opencl-dev

# 2. 检查用户组权限
sudo usermod -a -G render $USER
sudo usermod -a -G video $USER
# 注销并重新登录以应用权限更改

# 3. 检查显卡是否被正确识别
lspci | grep -E "VGA|Display"
```

#### 9.1.2 OpenCL构建失败

```bash
# 检查OpenCL构建日志
cat /tmp/openpilot/modeld.log | grep -i "opencl\|build\|error"

# 解决方案：
# 1. 确保OpenCL驱动版本与项目兼容
# 2. 尝试降低OpenCL优化级别
# 3. 检查GPU内存是否充足
```

#### 9.1.3 OpenCL内存分配失败

```bash
# 检查GPU内存使用情况
rocm-smi --showmeminfo vram  # AMD显卡
nvidia-smi --query-gpu=memory.used --format=csv  # NVIDIA显卡

# 解决方案：
# 1. 关闭其他占用GPU内存的应用
# 2. 增加系统交换空间
# 3. 尝试使用CPU模式运行（临时解决方案）
export OPENCL_DEVICE_TYPE=CPU
```

### 9.2 摄像头相关问题

#### 9.2.1 摄像头无法识别

```bash
# 检查摄像头设备
ls -la /dev/video*

# 检查摄像头权限
sudo chmod 666 /dev/video0

# 检查摄像头是否被其他程序占用
lsof /dev/video0

# 如果没有摄像头设备，检查USB连接
lsusb | grep -i cam

# 重启摄像头服务
sudo modprobe -r uvcvideo
sudo modprobe uvcvideo
```

#### 9.2.2 摄像头画面黑屏或闪烁

```bash
# 检查摄像头分辨率设置
v4l2-ctl -d /dev/video0 --list-formats-ext

# 尝试降低分辨率
export WEBCAM_WIDTH=1280
export WEBCAM_HEIGHT=720
export WEBCAM_FPS=30

# 检查摄像头电源供应（USB摄像头）
# 尝试使用USB 3.0端口
# 避免使用USB集线器（可能供电不足）
```

#### 9.2.3 摄像头延迟过高

```bash
# 检查系统资源使用情况
top -p $(pgrep camerad)

# 尝试降低摄像头分辨率
# 关闭其他占用CPU/GPU资源的应用
# 确保使用USB 3.0端口（如果支持）
```

### 9.3 进程相关问题

#### 9.3.1 进程启动失败

```bash
# 检查进程日志
tail -f /tmp/openpilot/<process_name>.log

# 检查进程配置
cat system/manager/process_config.py | grep -A 5 "<process_name>"

# 手动启动进程以查看错误
python -m system.<module>.<process_name>

# 检查Python依赖
pip list | grep -i <required_dependency>
```

#### 9.3.2 进程意外退出

```bash
# 检查核心转储文件
ls -la /tmp/openpilot/*.core

# 使用gdb分析核心转储
gdb <executable_path> <core_file_path>

# 检查系统资源限制
ulimit -a

# 增加进程文件描述符限制
echo "ulimit -n 65535" >> ~/.bashrc
source ~/.bashrc
```

#### 9.3.3 特定进程无法在PC上运行

```bash
# 检查进程是否在PC上禁用
cat system/manager/process_config.py | grep -A 5 "<process_name>" | grep "enabled="

# 如果enabled=not PC，说明该进程在PC上默认禁用
# 要启用该进程，修改process_config.py
# 例如启用sensord进程
sed -i 's/enabled=not PC/enabled=True/' system/manager/process_config.py
```

### 9.4 UI相关问题

#### 9.4.1 UI显示问题

```bash
# 调整UI缩放比例
export SCALE=2

# 禁用全屏模式
export WINDOWED=1

# 检查显卡驱动是否最新
# 对于AMD显卡
apt-get install -y xserver-xorg-video-amdgpu

# 对于NVIDIA显卡
apt-get install -y nvidia-driver-535

# 检查是否有其他窗口管理器冲突
# 暂时关闭其他桌面环境或窗口管理器
```

#### 9.4.2 UI响应缓慢

```bash
# 检查系统资源使用情况
htop -p $(pgrep -d, -f "python.*ui")

# 启用轻量级模式
export LITE=1

# 降低UI分辨率
export UI_RESOLUTION=720p
```

### 9.5 权限相关问题

#### 9.5.1 无法访问设备文件

```bash
# 检查设备文件权限
ls -la /dev/video* /dev/tty* /dev/usb* /dev/sd*

# 为用户添加适当的权限
sudo usermod -a -G dialout $USER  # 串行设备
sudo usermod -a -G plugdev $USER  # USB设备
sudo usermod -a -G disk $USER     # 存储设备
# 注销并重新登录以应用权限更改
```

#### 9.5.2 执行权限问题

```bash
# 检查脚本执行权限
chmod +x ./launch_openpilot.sh
chmod +x ./tools/*.sh

# 检查Python模块是否可执行
chmod +x -R ./selfdrive/
```

### 9.6 环境配置问题

#### 9.6.1 环境变量未生效

```bash
# 检查.env文件内容
cat .env

# 确保环境变量被正确加载
source .env

# 验证环境变量
printenv | grep -E "ZMQ|OPENCL|USE_WEBCAM|PYTHONPATH"

# 如果使用bash脚本启动，确保脚本正确加载.env文件
# 在launch_openpilot.sh中添加：
# if [ -f .env ]; then
#   source .env
# fi
```

#### 9.6.2 Python路径错误

```bash
# 检查Python路径
echo $PYTHONPATH

# 确保PYTHONPATH包含项目根目录
export PYTHONPATH=$(pwd):$PYTHONPATH

# 测试Python模块导入
python -c "import cereal.messaging; print('Import successful')"
```

### 9.7 依赖安装问题

#### 9.7.1 系统依赖安装失败

```bash
# 检查Ubuntu版本
lsb_release -a

# 更新包列表
apt-get update

# 尝试手动安装失败的依赖
apt-get install -y <failed_dependency>

# 如果是特定版本问题，尝试使用--fix-missing选项
apt-get install -f -y
```

#### 9.7.2 Python依赖安装失败

```bash
# 检查Python版本
python --version

# 确保使用项目推荐的Python版本（3.10+）

# 检查uv包管理器
which uv

# 尝试重新安装Python依赖
rm -rf ~/.cache/uv
./tools/install_python_dependencies.sh

# 如果仍然失败，尝试手动运行uv sync
uv sync --frozen --all-extras

**注意**：请不要使用`pip install`命令手动安装依赖，这可能导致依赖版本冲突。所有依赖都应通过`pyproject.toml`和`uv sync`管理。
```

### 9.8 性能相关问题

#### 9.8.1 系统卡顿或响应缓慢

```bash
# 检查CPU和内存使用情况
top

# 检查GPU使用情况
rocm-smi --showutilization  # AMD显卡
nvidia-smi dmon  # NVIDIA显卡

# 解决方案：
# 1. 启用轻量级模式
export LITE=1

# 2. 调整线程数
export OMP_NUM_THREADS=8

# 3. 关闭不必要的后台进程
pkill -f "chrome|firefox|steam"  # 示例：关闭浏览器和游戏
```

#### 9.8.2 模型推理速度慢

```bash
# 检查模型d日志
cat /tmp/openpilot/modeld.log | grep -i "fps\|latency\|inference"

# 解决方案：
# 1. 确保OpenCL加速已启用
# 2. 尝试降低模型复杂度（如果支持）
# 3. 关闭其他占用GPU资源的应用
```

### 9.9 通信相关问题

#### 9.9.1 ZMQ通信错误

```bash
# 检查ZMQ是否已启用
echo $ZMQ

# 如果未启用，添加到.env文件
echo "export ZMQ=1" >> .env

# 检查ZMQ端口是否被占用
netstat -tulpn | grep 5555

# 如果端口被占用，尝试修改端口配置或杀死占用进程
pkill -f "python.*messaging"
```

### 9.10 构建相关问题

#### 9.10.1 构建失败

```bash
# 检查构建日志
cat /tmp/scons.log | grep -i "error\|warning"

# 检查编译器是否正确安装
gcc --version
clang --version

# 检查构建依赖
apt-get install -y build-essential clang capnproto libcapnp-dev

# 清理之前的构建并重新构建
scons -c
scons -j$(nproc)
```

#### 9.10.2 架构检测错误

```bash
# 检查当前架构
uname -m

# 如果显示不是x86_64，检查系统是否为64位
file /sbin/init

# 确保构建命令正确
arch=$(uname -m)
echo "Building for architecture: $arch"
scons -j$(nproc) ARCH=$arch
```

### 9.11 传感器模拟问题

#### 9.11.1 模拟传感器不工作

```bash
# 确保启用了传感器模拟
export SIMULATE_SENSORS=1

# 检查传感器模拟日志
cat /tmp/openpilot/sensord.log | grep -i "simulate\|mock"

# 检查传感器配置
cat system/sensord/sensord.py | grep -A 10 "simulate"
```

### 9.12 通用故障排除步骤

1. **查看日志**：首先检查相关进程的日志文件
   ```bash
   tail -f /tmp/openpilot/*.log
   ```

2. **验证环境**：确保所有环境变量正确设置
   ```bash
   printenv | grep -E "ZMQ|PYTHONPATH|USE_WEBCAM|OPENCL"
   ```

3. **检查依赖**：确保所有系统和Python依赖都已正确安装
   ```bash
   ./tools/install_ubuntu_dependencies.sh
   ./tools/install_python_dependencies.sh
   ```

4. **验证硬件**：确保所有硬件设备都被正确识别和配置
   ```bash
   lsusb
   lspci
   clinfo
   ```

5. **重启服务**：尝试重启carrotpilot服务
   ```bash
   pkill -f "python.*openpilot|modeld|loggerd|camerad"
   ./launch_openpilot.sh
   ```

6. **检查更新**：确保使用最新的项目代码和驱动
   ```bash
   git pull
   git lfs pull
   apt-get update && apt-get upgrade -y
   ```

通过以上故障排除方法，您应该能够解决在X86平台上使用carrotpilot时遇到的大多数问题。如果问题仍然存在，建议查看项目的GitHub Issues页面或加入社区讨论寻求帮助。

## 10. 开发与定制

### 10.1 修改硬件配置

如果需要修改PC硬件配置，可以编辑：
- `system/hardware/pc/hardware.py`: PC硬件抽象层
- `system/hardware/pc/hardware.h`: C++硬件定义

### 10.2 添加新功能

项目采用模块化设计，添加新功能时：
1. 创建新的模块或修改现有模块
2. 在`system/manager/process_config.py`中添加进程配置
3. 确保在PC上正确测试

## 11. 技术支持

- **GitHub Issues**: 在项目仓库提交问题
- **社区论坛**: 加入carrotpilot社区寻求帮助
- **Discord**: 参与discord.comma.ai讨论
- **文档**: 查看项目docs目录下的文档

## 12. 安全声明

- carrotpilot是自动驾驶辅助系统，不是全自动驾驶系统
- 驾驶过程中请始终保持专注，随时准备接管车辆
- 遵守当地交通法规
- 在PC上测试时，确保在安全的环境中进行

## 13. 桌面启动图标和开机自动启动

为了方便日常使用，您可以创建桌面启动图标和设置开机自动启动。

### 13.1 创建桌面启动图标

#### 方法一：手动创建.desktop文件

1. **创建桌面启动文件**：
```bash
# 创建桌面启动文件
cat > ~/Desktop/carrotpilot.desktop << 'EOF'
[Desktop Entry]
Version=1.0
Type=Application
Name=carrotpilot C3
Comment=carrotpilot C3 Autonomous Driving Assistant
Exec=/bin/bash -c "cd /home/ubuntu/carrotpilot && ./launch_chffrplus.sh"
Icon=/home/ubuntu/carrotpilot/selfdrive/assets/icon.png
Categories=Utility;
Terminal=true
StartupNotify=false
EOF

# 路径已设置为实际路径，无需替换

# 设置可执行权限
chmod +x ~/Desktop/carrotpilot.desktop
```

2. **使用项目图标**（如果可用）：
```bash
# 检查是否有图标文件
if [ -f "/home/ubuntu/carrotpilot/selfdrive/assets/icon.png" ]; then
    echo "使用项目图标文件"
else
    # 使用系统默认图标
    sed -i "s|Icon=/home/ubuntu/carrotpilot/selfdrive/assets/icon.png|Icon=system-run|g" ~/Desktop/carrotpilot.desktop
fi
```

#### 方法二：使用图形界面创建

1. 右键点击桌面，选择"创建启动器"或"创建快捷方式"
2. 填写以下信息：
   - **名称**: carrotpilot C3
   - **命令**: `/bin/bash -c "cd /home/ubuntu/carrotpilot && ./launch_chffrplus.sh"`
- **工作目录**: /home/ubuntu/carrotpilot
   - **图标**: 选择项目中的图标文件或系统图标

### 13.2 设置开机自动启动

#### 方法一：使用systemd服务（推荐）

1. **创建systemd服务文件**：
```bash
# 创建服务文件
sudo tee /etc/systemd/system/carrotpilot.service > /dev/null << EOF
[Unit]
Description=carrotpilot C3 Autonomous Driving Assistant
After=network.target
Wants=network.target

[Service]
Type=simple
User=$USER
WorkingDirectory=$(pwd)
Environment=DISPLAY=:0
Environment=XAUTHORITY=/home/$USER/.Xauthority
ExecStart=$(pwd)/launch_chffrplus.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

2. **启用并启动服务**：
```bash
# 重新加载systemd配置
sudo systemctl daemon-reload

# 启用开机自启动
sudo systemctl enable carrotpilot.service

# 立即启动服务
sudo systemctl start carrotpilot.service

# 检查服务状态
sudo systemctl status carrotpilot.service
```

#### 方法二：使用桌面环境自启动

1. **GNOME桌面环境**：
```bash
# 创建自启动文件
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/carrotpilot.desktop << EOF
[Desktop Entry]
Type=Application
Name=Carrotpilot Pc
Exec=gnome-terminal --title="Carrotpilot Logs" -- bash -c "cd /home/ubuntu/carrotpilot && bash /home/ubuntu/carrotpilot/nana-guide/start_carrotpilot.sh"
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
EOF
```

2. **KDE桌面环境**：
```bash
# 创建自启动脚本
cat > ~/.config/autostart/carrotpilot.sh << EOF
#!/bin/bash
cd $(pwd)
./launch_chffrplus.sh
EOF
chmod +x ~/.config/autostart/carrotpilot.sh

# 添加到KDE自启动
kwriteconfig5 --file kwinrc --group Autostart --key carrotpilot "$(pwd)/launch_chffrplus.sh"
```

#### 方法三：使用crontab（简单方法）

```bash
# 编辑当前用户的crontab
crontab -e

# 添加以下行（在@reboot行）：
@reboot sleep 30 && cd /home/ubuntu/carrotpilot && ./launch_chffrplus.sh
```

### 13.3 启动脚本优化

为了更好的桌面集成，您可以创建一个优化的启动脚本：

```bash
# 创建优化的启动脚本
cat > start_carrotpilot.sh << 'EOF'
#!/bin/bash

# 设置工作目录
cd "$(dirname "$0")"

# 检查是否在桌面环境中
if [ -z "$DISPLAY" ]; then
    echo "错误：未检测到桌面环境"
    echo "请确保在图形界面中运行此脚本"
    exit 1
fi

# 设置环境变量
export PYTHONPATH="$(pwd)"
export ZMQ=1

# 检查虚拟环境
if [ -f ".venv/bin/activate" ]; then
    source .venv/bin/activate
fi

# 启动carrotpilot
echo "启动carrotpilot C3..."
./launch_chffrplus.sh
EOF

chmod +x start_carrotpilot.sh
```

### 13.4 注意事项

1. **权限问题**：确保启动脚本有执行权限
2. **路径问题**：使用绝对路径或正确的工作目录
3. **环境变量**：确保必要的环境变量已设置
4. **依赖检查**：启动前检查所有依赖是否已安装
5. **日志记录**：建议将输出重定向到日志文件以便调试

---

希望本指南能帮助您在Ryzen 7 4700U等X86处理器上成功使用carrotpilot项目！

## 附录：X86平台特有功能

### 进程差异

在X86平台上，以下进程默认不运行：
- `sensord`: 传感器数据收集
- `tombstoned`: 崩溃报告
- `updated`: 系统更新
- `qcomgpsd`: GPS数据处理

### UI差异

- 支持鼠标和键盘输入
- 窗口模式运行
- 自动适应屏幕分辨率

### 硬件功能差异

- 没有内置的IMU、GPS等传感器
- 使用USB摄像头替代专用摄像头
- 没有内置的蜂窝网络支持
- 使用软件模拟的IMEI和序列号
