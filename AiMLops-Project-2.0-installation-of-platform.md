# Gear We Use

## Hardware & Operating Systems

- **macOS**: MacBooks with [Homebrew](https://brew.sh/) package manager
- **Windows**: Machines running [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install) (Windows Subsystem for Linux)
- **Linux**: Ubuntu instances in cloud environments

## Required Software

- **Docker**: Required for both local and cloud installations
- **JupyterLAB Desktop**: For notebook-based development and testing

## Repository Information

We maintain a forked repository of the OSS MLOPS Platform:

- **Original Repository**: [OSS-MLOPS-PLATFORM/oss-mlops-platform](https://github.com/OSS-MLOPS-PLATFORM/oss-mlops-platform)
- **Our Repository**: [ictaiproject/oss-mlops-platform](https://github.com/ictaiproject/oss-mlops-platform)

### Working Branches

- Main branch: [ictaiproject/oss-mlops-platform](https://github.com/ictaiproject/oss-mlops-platform)
- Ayush's branch: [ictaiproject/oss-mlops-platform/tree/ayush](https://github.com/ictaiproject/oss-mlops-platform/tree/ayush)
- HTTPS setup branch: [ictaiproject/oss-mlops-platform/tree/https-setup-script](https://github.com/ictaiproject/oss-mlops-platform/tree/https-setup-script)

## Cloud Environment

- **CSC IT Center for Science**: Access via SSH through the [CSC portal](https://my.csc.fi/login)

## Installation Instructions

### Local Setup

1. Ensure Docker is installed and running
2. Run the installation script:
   ```bash
   ./setup.sh
   ```
3. **Important Configuration Options**:
   - Select standalone KFP and KServe
   - Answer **NO** to Docker registry and Ray questions
   - Use the recommended Kubernetes version

### Prerequisites Checklist

- [x] Docker installed and running
- [x] Access to GitHub repository
- [x] Appropriate development environment (macOS/Homebrew, Windows/WSL2, or Linux/Ubuntu)

> **Note**: Installation will not complete successfully without Docker properly configured on your system.

