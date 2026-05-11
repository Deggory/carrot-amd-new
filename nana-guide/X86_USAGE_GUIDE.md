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

- **Process Temporary Logs**: Stored in the `/tmp/openpilot/` directory, named according to the process (e.g., `manager.log`, `modeld.log`).
- **Swaglog System Logs**: Stored in the `~/.comma/log/` directory (corresponding to `Paths.swaglog_root()`).
- **Main Driving Logs**: Stored in the `~/.comma/media/0/realdata/` directory (corresponding to `Paths.log_root()`).
- **Console Output**: The console log level can be controlled via the `LOGPRINT` environment variable.

**Path Explanation**:
- `~/.comma/` is the main directory for carrotpilot in a PC environment.
- The storage path for the main driving logs can be customized via the `LOG_ROOT` environment variable.

#### 7.2.2 Viewing Logs

```bash
# View logs for all carrotpilot processes
ls -la /tmp/openpilot/*.log

# View manager logs in real-time
tail -f /tmp/openpilot/manager.log

# View all logs in real-time (using multitail or tmux split windows)
multitail /tmp/openpilot/*.log

# View the latest Swaglog system log files
ls -la ~/.comma/log/swaglog.* | tail -n 5

# View Swaglog system logs in real-time
tail -f ~/.comma/log/swaglog.*

# View the main driving log directory
ls -la ~/.comma/media/0/realdata/
```

#### 7.2.3 Log Management Mechanisms

carrotpilot utilizes two primary log management mechanisms:

##### Swaglog System Log Management
- **Rotation Policy**:
- Time Interval: A new log file is automatically created every 60 seconds.
- File Size: Maximum size of 256KB per individual file.
- Retention Count: By default, 2500 log files are retained.
- **File Naming**: Uses an incrementing sequence number naming scheme (e.g., `swaglog.0000000001`, `swaglog.0000000002`)

##### Main Driving Log Management
- **Segmentation Mechanism**:
- Default log segment duration is 60 seconds (adjustable via the `LOGGERD_SEGMENT_LENGTH` environment variable).
- Dual rotation mechanism based on both time and camera status.
- **Encoding Configuration**:
- The PC environment utilizes `BIG_BOX_LOSSLESS` encoding (lossless compression).
- Supports the highly efficient Cereal serialization format.

#### 7.2.4 Environment Variable Configuration

The behavior of the logging system can be controlled via the following environment variables:

```bash
# Customize the storage path for main driving logs
export LOG_ROOT="/path/to/custom/logs"

# Control the console log level (debug/info/warning/error)
export LOGPRINT="debug"

# Modify the log segment length (in seconds) when in test mode
export LOGGERD_TEST=1
export LOGGERD_SEGMENT_LENGTH=30

# Add a path prefix for multi-instance deployments
export OPENPILOT_PREFIX="_instance1"
```

#### 7.2.5 Controlling Log Levels

```bash
# Set the console log level to debug
export LOGPRINT=debug

# Set the console log level to info
export LOGPRINT=info

# Set the console log level to warning (default)
export LOGPRINT=warning
```

### 7.3 Debugging Tools and Techniques

#### 7.3.1 Built-in Debugging Tools

- **cabana**: View and analyze CAN data
```bash
# Run cabana
./tools/cabana/cabana.py
```

- **replay**: Replay driving logs
```bash
# Replay a log
./tools/replay/replay.py <route-or-filename>
```

- **debug_console**: Debug console
```bash
# Run the debug console
./tools/debug_console.py
```

#### 7.3.2 Process Management and Monitoring

```bash
# View all carrotpilot processes
ps aux | grep -E
``` "python.*openpilot|modeld|loggerd|camerad|logmessaged"

# Monitor process resource usage using htop
htop -p $(pgrep -d, -f "python.*openpilot|modeld|loggerd|camerad")

# View the process tree
tree $(pgrep -d, -f "python.*openpilot|modeld|loggerd|camerad")
```

#### 7.3.3 Network and Communication Debugging

```bash
# View ZMQ connections and ports
netstat -tulpn | grep python

# View ZMQ messages using zmq-tools
# Install zmq-tools: sudo apt-get install -y zmq-tools
zmq_sub tcp://127.0.0.1:5555
```

#### 7.3.4 Debugging Python Code

```bash
# Debug a specific module using pdb
python -m pdb system/loggerd/loggerd.py

# Set breakpoints in the code
# Add the following where a breakpoint is needed: import pdb; pdb.set_trace()
```

#### 7.3.5 Debugging C++ Code

```bash
# Debug a C++ process using gdb
gdb --args system/modeld/modeld

# Attach to a running process
gdb -p $(pgrep modeld)
```

### 7.4 Troubleshooting Common Issues

#### 7.4.1 Process Fails to Start

```bash
# Check process logs
tail -f /tmp/openpilot/<process_name>.log

# Check process configuration
cat system/manager/process_config.py | grep -A 5 "<process_name>"

# Manually start the process to view errors
python -m system.<module>.<process_name>
```

#### 7.4.2 Camera Not Working

```bash
# Check camera devices
ls -la /dev/video*

# Check camera permissions
sudo chmod 666 /dev/video0

# Test the camera using ffplay
ffplay /dev/video0

# Check camera process logs
tail -f /tmp/openpilot/webcamerad.log  # For USB cameras
tail -f /tmp/openpilot/camerad.log      # For dedicated cameras
```

#### 7.4.3 OpenCL Acceleration Issues

```bash
# Check OpenCL devices
clinfo

# Check OpenCL drivers
lsmod | grep amdgpu  # For AMD GPUs
lsmod | grep nvidia  # For NVIDIA GPUs

# Set OpenCL device
# View available devices
export OPENCL_SHOW_DEVICES=1
python -c "from openpilot.common.clutil import get_cl_device; get_cl_device()"

# Set a specific device
export OPENCL_DEVICE=0
```

#### 7.4.4 Performance Issues

```bash
# Check CPU and memory usage
top

# Check GPU usage (For AMD GPUs)
rocm-smi

# Check GPU usage (For NVIDIA GPUs)
nvidia-smi

# Adjust thread count
export OMP_NUM_THREADS=8  # Adjust based on the number of CPU cores

# Use Lite Mode
export LITE=1
```

### 7.5 Testing and Debugging Best Practices

1. **Isolate the Test Environment**: Use an independent environment for testing to avoid impacting the production environment.
2. **Debug Incrementally**: Start with simple functions and gradually debug more complex ones.
3. **Document Issues**: Keep detailed records of the problems encountered during testing and their corresponding solutions.
4. **Utilize Logs**: Make effective use of logs to record key information, facilitating the debugging process.
5. **Ensure Test Coverage**: Verify that tests cover major functionalities as well as edge cases.
6. **Monitor Performance**: Monitor system resource usage throughout the testing process.

By applying these testing and debugging methods, you can gain a better understanding of—and effectively resolve—the issues encountered when using carrotpilot on the X86 platform.

## 8. X86 Platform Optimization

### 8.1 Performance Optimization

#### 8.1.1 OpenCL Acceleration Optimization

**carrotpilot enables OpenCL acceleration by default**; the system will automatically detect and utilize available OpenCL devices for AI model inference. The following outlines the default configuration logic for OpenCL:

**Default Behavior:**
- **Automatic Device Detection:** Upon startup, carrotpilot automatically scans for all available OpenCL platforms and devices.
- **GPU Priority:** The system prioritizes GPU devices (`CL_DEVICE_TYPE_GPU`) for AI model inference.
- **Fallback Mechanism:** If a GPU is unavailable, the system automatically falls back to using a CPU device (`CL_DEVICE_TYPE_CPU`).
- **Error Handling:** If no OpenCL devices are found, the system reports an error and terminates the program.

**Device Selection Logic (common/clutil.cc):**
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

**Verifying OpenCL Functionality:**
```bash
# Check system OpenCL devices
clinfo

# View device information within carrotpilot
python -c "from openpilot.common.clutil import get_cl_device; get_cl_device()"

# View detailed OpenCL device information (for debugging)
export OPENCL_SHOW_DEVICES=1
./launch_openpilot.sh
```

**Optimization Suggestions:**

1. **Select the Appropriate OpenCL Device Type**
- The GPU device is used by default, but you can switch to the CPU or an accelerator as needed.
- For integrated graphics (such as the Vega 7 on the Ryzen 7 4700U), the GPU typically offers the best performance.

2. **Verify the OpenCL Device**
```bash
# Check OpenCL devices
clinfo

# Monitor GPU usage
rocm-smi  # For AMD graphics cards
nvidia-smi  # For NVIDIA graphics cards
```

3. **Adjust OpenCL Build Parameters**
- Optimization parameters can be set during the OpenCL program build process.
- Example: `cl_program_from_source(ctx, device_id, src, "-cl-fast-relaxed-math")`

4. **Ensure Driver Compatibility**
- For the Ryzen 7 4700U, using AMD ROCm driver version 6.2+ is recommended.
- Regularly update drivers to benefit from performance improvements.

#### 8.1.2 CPU Optimization

1. **Core Allocation Optimization**
```bash
# Adjust the number of threads based on the CPU core count (the Ryzen 7 4700U has 8 cores)
echo "export OMP_NUM_THREADS=8" >> .env

# Set process priority
nice -n -10 ./launch_openpilot.sh
```

2. **CPU Frequency Control**
```bash
# For Intel CPUs
cpupower frequency-set -g performance

# For AMD CPUs
sudo apt-get install -y cpupowerutils
cpupower frequency-set -g performance
```

3. **Disable Unnecessary CPU Features**
```bash
# Disable Hyper-Threading (if necessary)
echo "export DISABLE_HYPERTHREADING=1" >> .env
```

#### 8.1.3 Memory Optimization

1. **Memory Allocation Optimization**
```bash
# Increase available memory for Python processes
echo "export PYTHON_LIMITED_API=1" >> .env

# Set memory limit (Optional)
echo "export MEMORY_LIMIT=16GB" >> .env
```

2. **Reduce Memory Fragmentation**
- Periodically restart carrotpilot to free up memory
- Close unnecessary background processes

3. **Use Swap Space**
```bash
# Check swap space
free -h

# Increase swap space if needed
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

#### 8.1.4 Storage Optimization

1. **Use an SSD**
- Ensure carrotpilot is installed on an SSD to improve model loading and data read/write speeds

2. **Optimize Temporary File Location**
```bash
# Point the temporary file directory to a location on the SSD
echo "export TMPDIR=/path/to/ssd/tmp" >> .env
```

3. **Reduce Log Writes**
```bash
# Lower the log level to reduce disk writes
echo "export LOGPRINT=warning" >> .env
```

### 8.2 Power Management

1. **Power Mode Adjustment**
```bash
# Disable power-saving mode (to boost performance)
echo "export POWER_SAVE=0" >> .env

# Or enable performance mode
echo "export PERFORMANCE_MODE=1" >> .env
```

2. **Temperature Monitoring and Cooling**
```bash
# Monitor CPU temperature
sensors

# Monitor GPU temperature
rocm-smi --showtemp  # AMD Graphics Cards
nvidia-smi -q -d TEMPERATURE  # NVIDIA Graphics Cards
```

3. **Laptop Power Optimization**
- Connect the power adapter for optimal performance
- Use a high-performance power plan

### 8.3 Display Settings

1. **Resolution and Scaling Optimization**
```bash
# Set UI scaling ratio
echo "export SCALE=2" >> .env  # 2x scaling recommended for high-resolution screens

# Disable full-screen mode
echo "export WINDOWED=1" >> .env
```

2. **Graphics Rendering Optimization**
- Ensure your graphics card drivers support OpenGL ES 3.0+.
- For integrated graphics, enable hardware acceleration.

### 8.4 Network Optimization

1. **Reduce Network Latency**
- Use a wired network connection (if possible).
- Disable unnecessary network services.

2. **Data Upload Optimization**
```bash
# Limit data upload rate
echo "export UPLOAD_RATE_LIMIT=1000000" >> .env  # 1 Mbps

# Disable automatic data uploads
echo "export DISABLE_UPLOAD=1" >> .env
```

### 8.5 Lightweight Mode

Enabling Lightweight Mode can significantly boost performance:

```bash
echo "export LITE=1" >> .env
```

Lightweight Mode will:
- Disable certain non-essential features.
- Reduce memory usage.
- Lower CPU load.

### 8.6 Performance Monitoring and Analysis

1. **Real-time Performance Monitoring**
```bash
# Use htop to monitor CPU and memory usage
htop -p $(pgrep -d, -f "python.*openpilot|modeld|loggerd|camerad")

# Monitor GPU usage
rocm-smi --showutilization  # For AMD GPUs
nvidia-smi dmon  # For NVIDIA GPUs
```

2. **Performance Analysis Tools**
```bash
# Use perf to analyze CPU performance
perf record -F 99 -p $(pgrep modeld) -- sleep 30
perf report

# Use nvprof to analyze CUDA performance (NVIDIA)
nvprof ./system/modeld/modeld
```

3. **Log Analysis**
```bash
# View performance-related logs
grep -i "performance" /tmp/openpilot/*.log
grep -i "fps" /tmp/openpilot/modeld.log
```

By applying the optimization measures outlined above, you can—on a Ryzen 7— Achieve the optimal carrotpilot performance experience on x86 processors such as the 4700U. ## 9. Troubleshooting Common Issues

### 9.1 OpenCL-Related Errors

#### 9.1.1 OpenCL Device Not Found

```bash
# Check for OpenCL devices
clinfo

# If there is no output or it displays "No devices found":
# 1. Check if the drivers are installed correctly
# For AMD Ryzen 7 4700U:
apt-get install -y rocm-opencl rocm-opencl-dev

# 2. Check user group permissions
sudo usermod -a -G render $USER
sudo usermod -a -G video $USER
# Log out and log back in to apply the permission changes

# 3. Check if the graphics card is correctly recognized
lspci | grep -E "VGA|Display"
```

#### 9.1.2 OpenCL Build Failure

```bash
# Check the OpenCL build logs
cat /tmp/openpilot/modeld.log | grep -i "opencl\|build\|error"

# Solutions:
# 1. Ensure the OpenCL driver version is compatible with the project
# 2. Try lowering the OpenCL optimization level
# 3. Check if there is sufficient GPU memory available
```

#### 9.1.3 OpenCL Memory Allocation Failure

```bash
# Check GPU memory usage
rocm-smi --showmeminfo vram  # AMD Graphics Cards
nvidia-smi --query-gpu=memory.used --format=csv  # NVIDIA Graphics Cards

# Solutions:
# 1. Close other applications that are consuming GPU memory
# 2. Increase the system swap space
# 3. Try running in CPU mode (temporary workaround)
export OPENCL_DEVICE_TYPE=CPU
```

### 9.2 Camera-Related Issues

#### 9.2.1 Camera Not Recognized

```bash
# Check for camera devices
ls -la /dev/video*

# Check camera permissions
sudo chmod 666 /dev/video0

# Check if the camera is being used by another program
lsof /dev/video0

# If no camera devices are listed, check the USB connection
lsusb | grep -i cam

# Restart the camera service
sudo modprobe -r uvcvideo
sudo modprobe uvcvideo
```

#### 9.2.2 Camera feed is black or flickering

```bash
# Check camera resolution settings
v4l2-ctl -d /dev/video0 --list-formats-ext

# Try lowering the resolution
export WEBCAM_WIDTH=1280
export WEBCAM_HEIGHT=720
export WEBCAM_FPS=30

# Check camera power supply (for USB cameras)
# Try using a USB 3.0 port
# Avoid using USB hubs (may provide insufficient power)
```

#### 9.2.3 Excessive camera latency

```bash
# Check system resource usage
top -p $(pgrep camerad)

# Try lowering the camera resolution
# Close other applications consuming CPU/GPU resources
# Ensure a USB 3.0 port is used (if supported)
```

### 9.3 Process-related issues

#### 9.3.1 Process failed to start

```bash
# Check process logs
tail -f /tmp/openpilot/<process_name>.log

# Check process configuration
cat system/manager/process_config.py | grep -A 5 "<process_name>"

# Manually start the process to view errors
python -m system.<module>.<process_name>

#

#### 9.6.2 Python路径错误

```bash
# 检查Python路径
echo $PYTHONPATH

# 确保PYTHONPATH包含项目根目录
export PYTHONPATH=$(pwd):$PYTHONPATH

# 测试Python模块导入
python -c "import cereal.messaging; print('Import successful')"
```
### 9.7 Dependency Installation Issues

#### 9.7.1 System Dependency Installation Failure

```bash
# Check Ubuntu version
lsb_release -a

# Update package list
apt-get update

# Attempt to manually install the failed dependency
apt-get install -y <failed_dependency>

# If the issue involves specific versions, try using the --fix-missing option
apt-get install -f -y
```

#### 9.7.2 Python Dependency Installation Failure

```bash
# Check Python version
python --version

# Ensure you are using the Python version recommended by the project (3.10+)

# Check for the 'uv' package manager
which uv

# Attempt to reinstall Python dependencies
rm -rf ~/.cache/uv
./tools/install_python_dependencies.sh

# If it still fails, try running 'uv sync' manually
uv sync --frozen --all-extras

**Note:** Please do not use the `pip install` command to manually install dependencies, as this may lead to dependency version conflicts. All dependencies should be managed via `pyproject.toml` and `uv sync`. ```

### 9.8 Performance-Related Issues

#### 9.8.1 System Lag or Slow Response

```bash
# Check CPU and memory usage
top

# Check GPU usage
rocm-smi --showutilization  # AMD GPUs
nvidia-smi dmon  # NVIDIA GPUs

# Solutions:
# 1. Enable Lightweight Mode
export LITE=1

# 2. Adjust the number of threads
export OMP_NUM_THREADS=8

# 3. Close unnecessary background processes
pkill -f "chrome|firefox|steam"  # Example: Close browsers and games
```

#### 9.8.2 Slow Model Inference Speed

```bash
# Check modeld logs
cat /tmp/openpilot/modeld.log | grep -i "fps\|latency\|inference"

# Solutions:
# 1. Ensure OpenCL acceleration is enabled
# 2. Try reducing model complexity (if supported)
# 3. Close other applications consuming GPU resources
```

### 9.9 Communication-Related Issues

#### 9.9.1 ZMQ Communication Errors

```bash
# Check if ZMQ is enabled
echo $ZMQ

# If not enabled, add it to the .env file
echo "export ZMQ=1" >> .env

# Check if the ZMQ port is already in use
netstat -tulpn | grep 5555

# If the port is in use, try modifying the port configuration or killing the occupying process
pkill -f "python.*messaging"
```

### 9.10 Build-Related Issues

#### 9.10.1 Build Failure

```bash
# Check build logs
cat /tmp/scons.log | grep -i "error\|warning"

# Check if the compiler is installed correctly
gcc --version
clang --version

# Check build dependencies
apt-get install -y build-essential clang capnproto libcapnp-dev

# Clean previous builds and rebuild
scons -c
scons -j$(nproc)
```

#### 9.10.2 Architecture Detection Errors

```bash
# Check the current architecture
uname -m

# If the output is not x86_64, check if the system is 64-bit
file /sbin/init

# Ensure the build command is correct
arch=$(uname -m)
echo "Building for architecture: $arch"
scons -j$(nproc) ARCH=$arch
```

### 9.11 Sensor Simulation Issues

#### 9.11.1 Simulated Sensors Not Working

```bash
# Ensure sensor simulation is enabled
export SIMULATE_SENSORS=1

# Check sensor simulation logs
cat /tmp/openpilot/sensord.log | grep -i "simulate\|mock"

# Check sensor configuration
cat system/sensord/sensord.py | grep -A 10 "simulate"
```

### 9.12 General Troubleshooting Steps

1. **Check Logs**: First, inspect the log files for relevant processes.
```bash
tail -f /tmp/openpilot/*.log
```

2. **Verify Environment**: Ensure all environment variables are set correctly.
```bash
printenv | grep -E "ZMQ|PYTHONPATH|USE_WEBCAM|OPENCL"
```

3. **Check Dependencies**: Ensure all system and Python dependencies are installed correctly.
```bash
./tools/install_ubuntu_dependencies.sh
./tools/install_python_dependencies.sh
```

4. **Verify Hardware**: Ensure all hardware devices are correctly recognized and configured.
```bash
lsusb
lspci
clinfo
```

5. **Restart Services**: Try restarting the carrotpilot services.
```bash
pkill -f "python.*openpilot|modeld|loggerd|camerad"
./launch_openpilot.sh
```

6. **Check for Updates**: Ensure you are using the latest project code and drivers.
```bash
git pull
git lfs pull
apt-get update && apt-get upgrade -y
```

By following the troubleshooting methods above, you should be able to resolve most issues encountered while using carrotpilot on the X86 platform. If the issue persists, it is recommended to check the project's GitHub Issues page or join the community discussion to seek assistance.

## 10. Development and Customization

### 10.1 Modifying Hardware Configuration

If you need to modify the PC hardware configuration, you can edit the following files:
- `system/hardware/pc/hardware.py`: PC Hardware Abstraction Layer
- `system/hardware/pc/hardware.h`: C++ Hardware Definitions

### 10.2 Adding New Features

The project employs a modular design. When adding new features:
1. Create a new module or modify an existing one.
2. Add the process configuration in `system/manager/process_config.py`.
3. Ensure that the changes are thoroughly tested on a PC.

## 11. Technical Support

- **GitHub Issues**: Submit issues in the project repository.
- **Community Forum**: Join the carrotpilot community to seek assistance.
- **Discord**: Participate in discussions at discord.comma.ai.
- **Documentation**: Refer to the documentation located in the project's `docs` directory.

## 12. Safety Statement

- carrotpilot is an advanced driver-assistance system (ADAS), not a fully autonomous driving system.
- Always remain attentive while driving and be prepared to take over control of the vehicle at any time.
- Adhere to all local traffic laws and regulations.
- When testing on a PC, ensure that you do so in a safe and controlled environment.

## 13. Desktop Shortcuts and Automatic Startup

To facilitate daily usage, you can create a desktop shortcut and configure the system to launch automatically upon startup. ### 13.1 Creating a Desktop Launcher Icon

#### Method 1: Manually Creating a .desktop File

1. **Create the desktop launcher file**:
```bash
# Create the desktop launcher file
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

# The path has already been set to the actual path; no replacement is needed.

# Set executable permissions
chmod +x ~/Desktop/carrotpilot.desktop
```

2. **Use the project icon** (if available):
```bash
# Check if the icon file exists
if [ -f "/home/ubuntu/carrotpilot/selfdrive/assets/icon.png" ]; then
echo "Using the project icon file"
else
# Use the system default icon
sed -i "s|Icon=/home/ubuntu/carrotpilot/selfdrive/assets/icon.png|Icon=system-run|g" ~/Desktop/carrotpilot.desktop
fi
```

#### Method 2: Creating via the Graphical Interface

1. Right-click on the desktop and select "Create Launcher" or "Create Shortcut."
2. Fill in the following information:
- **Name**: carrotpilot C3
- **Command**: `/bin/bash -c "cd /home/ubuntu/carrotpilot && ./launch_chffrplus.sh"`
- **Working Directory**: /home/ubuntu/carrotpilot
- **Icon**: Select the icon file from the project directory or a system icon.

### 13.2 Setting Up Automatic Startup at Boot

#### Method 1: Using a systemd Service (Recommended)

1. **Create the systemd service file**:
```bash
# Create the service file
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

2. **Enable and Start the Service**:
```bash
# Reload systemd configuration
sudo systemctl daemon-reload

# Enable automatic startup at boot
sudo systemctl enable carrotpilot.service

# Start the service immediately
sudo systemctl start carrotpilot.service

# Check the service status
sudo systemctl status carrotpilot.service
```

#### Method 2: Using the Desktop Environment's Startup Manager

1. **GNOME Desktop Environment**:
```bash
# Create startup entry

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

# Set environment variables
export PYTHONPATH="$(pwd)"
export ZMQ=1

# Check for virtual environment
if [ -f ".venv/bin/activate" ]; then
source .venv/bin/activate
fi

# Launch carrotpilot
echo "Launching carrotpilot C3..."
./launch_chffrplus.sh
EOF

chmod +x start_carrotpilot.sh
```

### 13.4 Important Notes

1. **Permissions:** Ensure the startup script has execute permissions.
2. **Paths:** Use absolute paths or ensure the working directory is set correctly.
3. **Environment Variables:** Verify that all necessary environment variables have been set.
4. **Dependency Check:** Before launching, verify that all dependencies are installed.
5. **Logging:** It is recommended to redirect the output to a log file for easier debugging.

---

We hope this guide helps you successfully run the carrotpilot project on X86 processors, such as the Ryzen 7 4700U!

## Appendix: X86 Platform-Specific Features

### Process Differences

On the X86 platform, the following processes do not run by default:
- `sensord`: Sensor data collection
- `tombstoned`: Crash reporting
- `updated`: System updates
- `qcomgpsd`: GPS data processing

### UI Differences

- Supports mouse and keyboard input
- Runs in windowed mode
- Automatically adapts to screen resolution

### Hardware Feature Differences

- No built-in sensors (e.g., IMU, GPS)
- Uses USB cameras instead of dedicated cameras
- No built-in cellular network support
- Uses software-simulated IMEI and serial numbers
