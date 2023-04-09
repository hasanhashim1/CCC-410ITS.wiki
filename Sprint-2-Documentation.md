Here's a step-by-step guide

Step 1: Update and Upgrade Kali Linux
Open a terminal window and run the following commands to update and upgrade your Kali Linux system:
```
sudo apt update
sudo apt upgrade -y
```

Step 2: Install Required Dependencies
Wazuh requires some dependencies to be installed. Run the following command to install the required dependencies:
```
sudo apt install curl apt-transport-https lsb-release gnupg -y
```

Step 3: Import Wazuh GPG Key
Run the following command to import the Wazuh GPG key:
```
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/wazuh-archive.gpg
```

Step 4: Add Wazuh Repository
Run the following command to add the Wazuh repository to your Kali Linux system:
```
echo "deb https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
```

Step 5: Install Wazuh Manager
Run the following commands to install the Wazuh manager:
```
sudo apt update
sudo apt install wazuh-manager -y
```

Step 6: Install Wazuh Agent
Run the following commands to install the Wazuh agent:
```
sudo apt update
sudo apt install wazuh-agent -y
```

Step 7: Configure Wazuh Manager
After installing the Wazuh manager, you need to configure it. In the configuration file, you can customize various settings such as logging, email notifications, etc. Once you have made the necessary changes, save and close the file. Run the following command to open the Wazuh manager configuration file:
```
sudo nano /var/ossec/etc/ossec.conf
```
Step 8: Start Wazuh Services
Run the following commands to start the Wazuh manager and agent services:
```
sudo systemctl enable wazuh-manager
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-agent
```
Step 9: Verify Wazuh Installation
You can verify the Wazuh installation by checking the status of the Wazuh manager and agent services:
```
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-agent
```



















