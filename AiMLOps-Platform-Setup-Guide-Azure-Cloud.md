head to the https://portal.azure.com/
Login with your school email.
Head over to the virtual machines. 
# AiMLOps Platform Setup Guide on Azure Cloud

This guide provides step-by-step instructions to set up an AiMLOps Platform virtual machine (VM) on Azure Cloud.

---

## Prerequisites

- Access to [Azure Portal](https://portal.azure.com/).
- A valid school email to log in to Azure.
- An active **Azure for Students** subscription.

---

## Step 1: Create a Virtual Machine (VM)

1. Log in to the [Azure Portal](https://portal.azure.com/) using your school email credentials.
2. Navigate to **Virtual Machines** and click **Create** > **Virtual Machine**.
3. Configure the following settings:
   - **Subscription**: Choose **Azure for Students**.
   - **Resource Group**: Create a new resource group or select an existing one.
   - **Virtual Machine Name**: Enter a name of your choice.
   - **Region**: Select **East US** (as **North Europe** may have limited availability options).
   - **Image**: Select the latest **Ubuntu** version (e.g., Ubuntu 24.04).
   - **Size**: Choose a VM with **4 cores and 16 GB memory** (minimum tested configuration: 10 GB memory).

   > **Note**: Keep the rest of the settings as default unless you are confident about making changes.

![image](https://github.com/user-attachments/assets/8dd57f5f-c9b8-4aee-88aa-6e5ef2ea75ea)

4. During the setup process, download the **key pair** to your local computer when prompted.

---

![image](https://github.com/user-attachments/assets/9c51b1ef-8977-439c-b672-1a7797cdb505)

## Step 2: Deploy the Virtual Machine

1. Wait for the deployment process to complete.
2. Click on **Go to Resource** once the deployment is finished.

---


![image](https://github.com/user-attachments/assets/08493074-0053-442b-b75d-d8186bf6c781)

## Step 3: Connect to the Virtual Machine

1. Click on **Connect**.
2. Choose the **SSH in Browser** option for a hassle-free connection:
   - Check the box **I understand** and click **Connect**.
   - When prompted, type `yes` to proceed with the connection.

   > Alternatively, you can use the key pair downloaded earlier for SSH connection from your local machine.

3. Once connected, you will have access to the virtual machine via the browser.

---

![image](https://github.com/user-attachments/assets/ff80fd6c-fb46-4fce-8d28-af5d19be30de)

![image](https://github.com/user-attachments/assets/e596c5e0-791e-4ac2-8257-2785d8117810)

Connection will ask you to proceed with typing yes

![image](https://github.com/user-attachments/assets/e696e3e8-5c2f-437a-811f-3c7462148d16)

## Step 4: Prepare the Environment

1. Update the system and install Git:
   ```bash
   sudo apt update
   sudo apt install git -y
   ```

2. Clone the repository and switch to the specified branch:
   ```bash
   git clone --branch https-setup-script https://github.com/ictaiproject/oss-mlops-platform.git
   cd oss-mlops-platform
   ```

3. Verify that you are on the correct branch:
   ```bash
   git branch
   ```

4. Install the required dependencies:
   ```bash
   sudo apt install python3-pip -y
   pip install -r requirements.txt
   sudo apt install docker.io -y
   ```

---

## Step 5: Run the Setup Script

1. Execute the setup script:
   ```bash
   ./setup.sh
   ```
   > You can run the script with or without `sudo`, depending on your setup.

---

Congratulations! You have successfully set up the AiMLOps Platform on Azure Cloud. You can now proceed with your project.

---


