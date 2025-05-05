head to the https://portal.azure.com/
Login with your school email.
Head over to the virtual machines. 
Create new virtual machine
Subscription Azure for students
Resource group name as you wish
Virtual machine name as you wish
For the availability zones northeurope dont have much options at the moment so you need to change to US East for example
![image](https://github.com/user-attachments/assets/8dd57f5f-c9b8-4aee-88aa-6e5ef2ea75ea)
In this setup we choose 4 cores and 16gb memory. Bare in mind that system minimum we have tested is 10gb memory at minimum.
Image you can have Ubuntu latest during this project we have tested with Ubuntu 24.04.
Rest of the setup you can keep as it is. Only make changes if you are sure what you are changing.

![image](https://github.com/user-attachments/assets/9c51b1ef-8977-439c-b672-1a7797cdb505)
In creation you will be asked to save key pair to your computer

Wait for the deployment to finish.
![image](https://github.com/user-attachments/assets/08493074-0053-442b-b75d-d8186bf6c781)
Click go to resource. 
Click connect. You have two options one to connect and one to connect with bastion. In this test we use connect.
![image](https://github.com/user-attachments/assets/ff80fd6c-fb46-4fce-8d28-af5d19be30de)
Azure allows you to connect in browser which is hassle free option. You can also use keypair you downloaded earlier for the ssh connection.
In this test we user ssh in browser option.
Check the box I understand and click connect.
![image](https://github.com/user-attachments/assets/e596c5e0-791e-4ac2-8257-2785d8117810)
Connection will ask you to proceed with typing yes
![image](https://github.com/user-attachments/assets/e696e3e8-5c2f-437a-811f-3c7462148d16)

Gongratulations you have now connected to the virtual machine.

Run the following commands:
sudo apt update
sudo apt install git -y

Clone the repository:
git clone --branch https-setup-script https://github.com/ictaiproject/oss-mlops-platform.git

Verify the branch:
cd oss-mlops-platform
git branch

Install the dependencies:
sudo apt install python3-pip -y
pip install -r requirements.txt
sudo apt install docker.io -y

WEll done. You can continue to ./ setup.sh with sudo or without depending on your setup.


