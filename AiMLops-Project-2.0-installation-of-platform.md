# Gear We Use

## Hardware & Operating Systems

- **MacOS**: MacBooks with [Homebrew](https://brew.sh/) package manager.
- **Windows**: Machines running [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install) (Windows Subsystem for Linux).
- **Linux**: Ubuntu instances in cloud environments.

## Required Software

- **Docker**: Essential for both local and cloud installations.
- **JupyterLAB Desktop**: Used for notebook-based development and testing.

## Repository Information

We maintain a forked repository of the OSS MLOPS Platform:

- **Original Repository**: [OSS-MLOPS-PLATFORM/oss-mlops-platform](https://github.com/OSS-MLOPS-PLATFORM/oss-mlops-platform)
- **Our Repository**: [ictaiproject/oss-mlops-platform](https://github.com/ictaiproject/oss-mlops-platform)

### Working Branches

- **Main branch**: [ictaiproject/oss-mlops-platform](https://github.com/ictaiproject/oss-mlops-platform)  // Local installation
- **Ayush's branch**: [ictaiproject/oss-mlops-platform/tree/ayush](https://github.com/ictaiproject/oss-mlops-platform/tree/ayush) // Http Local installation
- **HTTPS setup branch**: [ictaiproject/oss-mlops-platform/tree/https-setup-script](https://github.com/ictaiproject/oss-mlops-platform/tree/https-setup-script)  // Https cloud installation
- **Local Branch**: [https://github.com/ictaiproject/oss-mlops-platform/tree/local](https://github.com/ictaiproject/oss-mlops-platform/tree/local) // Local and cloud installation with fixed image and Cpouta manual moving of file is automated

## Cloud Environment

- **CSC IT Center for Science**: Access via SSH through the [CSC portal](https://my.csc.fi/login).

## Installation Instructions

### Local Setup

1.  Ensure Docker is installed and running.
2.  Run the installation script:
    ```bash
    ./setup.sh
    ```
3.  **Important Configuration Options**:
    - Select standalone KFP and KServe.
    - Answer **NO** to Docker registry and Ray questions.
    - Use the recommended Kubernetes version.

### Prerequisites Checklist

- [x] Docker installed and running.
- [x] Access to the GitHub repository.
- [x] Appropriate development environment (macOS/Homebrew, Windows/WSL2, or Linux/Ubuntu).

---

## Platform Specific Configuration

### macOS Docker Configuration

- Ensure Docker Desktop for Mac has at least **12 GB of memory** allocated. You can configure this in Docker Desktop settings under "Resources".

### Windows WSL2 Configuration

To optimize WSL2 performance, especially when using Docker, configure its resource allocation via the `.wslconfig` file.

1.  **Open PowerShell as Administrator**.
2.  **Create or Edit the `.wslconfig` file**: Run the following command to open the file in Notepad. If the file doesn't exist, it will be created.
    ```powershell
    notepad $env:USERPROFILE\.wslconfig
    ```
3.  **Add Configuration Settings**: Paste the following configuration into the file. Adjust the values based on your system's resources, ensuring `memory` is set to at least **10GB**.
    ```ini
    [wsl2]
    memory=10GB       # Limit WSL2 VM memory usage (Minimum 10GB recommended)
    processors=4      # Allocate CPU cores (Adjust based on your CPU)
    swap=2GB          # Set swap file size
    localhostForwarding=true # Enable port forwarding from WSL2 to Windows localhost
    ```
    *   **memory**: Defines the maximum RAM WSL2 can consume. Set this to `10GB` or higher.
    *   **processors**: Specifies the number of CPU cores WSL2 can use. Adjust according to your system.

4.  **Save and Close**: Save the `.wslconfig` file and close Notepad.
5.  **Restart WSL**: Apply the changes by shutting down WSL. Open PowerShell (as administrator or regular user) and run:
    ```powershell
    wsl --shutdown
    ```
    WSL will automatically use the new settings the next time it starts.

> **Note**: The installation heavily relies on Docker. Ensure Docker is correctly installed, configured with sufficient resources (as detailed above), and running before starting the `./setup.sh` script.

**Note Windows**:Some case windows might crash when doing the WSL installation. This can be prevented by switching off integrated graphic card if there is additional graphic card on computer.