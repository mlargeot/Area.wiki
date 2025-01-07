<div style="text-align:center">
  <img src="https://github.com/user-attachments/assets/f92370ae-196c-437a-8437-972641222206" width="400" alt="logo"/>
</div>

# Build & Run
## Table of content

- [Prerequisites](#prerequisites)
    - [Docker Installation on Linux](#docker-installation-on-linux)
    - [Docker Installation on Windows](#docker-installation-on-windows)
    - [Using Curl (Alternative)](#using-curl-alternative)
    - [Ngrok Installation](#ngrok-installation)
- [Run the Project](#run-the-project)
    - [Setup Ngrok](#setup-ngrok)
    - [Linux / macOS](#linux--macOS)
    - [Windows (Command Prompt or PowerShell)](#windows-command-prompt-or-powershell)
- [Stop and Remove the Project](#stop-and-remove-the-project)
    - [Linux / macOS](#linux--macOS-1)
    - [Windows (Command Prompt or PowerShell)](#windows-command-prompt-or-powershell-1)
- [Build the APK](#build-the-apk)

## Prerequisites

The only prerequisites for running this project are `Docker` and `ngrok`. Please ensure both Docker and ngrok are installed on your system.

### Docker Installation on Linux

You can install Docker using the following command:

```bash
sudo apt update
sudo apt install docker docker-compose
```

### Docker Installation on Windows

1. **Download Docker Desktop**:  
   Go to the [official Docker website](https://www.docker.com/products/docker-desktop) and download Docker Desktop for Windows.

2. **Install Docker Desktop**:  
   Follow the installation instructions and ensure Docker Desktop is configured to use WSL 2 (if applicable). You may need to enable virtualization in your system's BIOS if it isn't already enabled.

3. **Start Docker Desktop**:  
   After installation, launch Docker Desktop. Ensure it is running by checking its status in the taskbar.

4. **Verify Installation**:  
   Open a command prompt or PowerShell and run:

   ```powershell
   docker --version
   docker-compose --version
   ```

   This will confirm that Docker and Docker Compose are correctly installed.

### Using Curl (Alternative)

If you prefer using `curl`, you can install Docker with this command (Linux):

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### Ngrok Installation

To install **ngrok** on your system, follow the official documentation corresponding to your operating system:

- **Linux**: Refer to the [official Linux installation guide](https://download.ngrok.com/linux) for step-by-step instructions.
- **Windows**: Follow the [official Windows installation guide](https://download.ngrok.com/windows?tab=download) to download and set up ngrok.

For additional installation methods or troubleshooting, visit the [ngrok installation documentation](https://download.ngrok.com/).

Then follow the `ngrok` configuration:
```bash
ngrok config add-authtoken <token>
```

## Run the Project

### Setup Ngrok

After installing the prerequisites, configure ngrok to expose `localhost:8080` to the internet.

```bash
ngrok http 8080
```

Copy the generated link and add it to the .env file located in the `backend/` directory using the following format:

```bash
WEBHOOK_ENDPOINT=$ENDPOINT 
#(e.g : WEBHOOK_ENDPOINT=https://644a-163-5-2-51.ngrok-free.app/)
```

Once ngrok is configured, you can proceed to build and run the project using the following commands.

### Linux / macOS

```bash
# Build and run the project
sudo docker-compose up --build

# Build and run the project in the background
sudo docker-compose up --build -d
```

### Windows (Command Prompt or PowerShell)

For Windows, `sudo` is not required. Use the following commands:

```powershell
# Build and run the project
docker-compose up --build

# Build and run the project in the background
docker-compose up --build -d
```

## Stop and Remove the Project

To stop and remove the project, use the following command:

### Linux / macOS

```bash
sudo docker-compose down -v
```

### Windows (Command Prompt or PowerShell)

```powershell
docker-compose down -v
```

## Build the APK
```powershell
cd frontend && npm run prebuild
cd android && eas build --platform android
```

alternatively if you want to build it by hand :
```powershell
cd frontend && npm run prebuild
cd android && ./gradlew :app:assembleRelease
```

---
Previous page: [Home](https://github.com/mlargeot/Area/wiki)<br>
Next page: [Get started]()<br>

