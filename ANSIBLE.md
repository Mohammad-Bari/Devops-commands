
# Ansible-Commands

## 1. Install Ansible
```powershell
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible

```
## 2. change hosts file permission
```powershell
cd /etc/ansible/
sudo chmod 664 hosts && sudo chown ubuntu hosts

worker nodes details need to update in hosts file
  [servers]
  worker-amazon ansible_host=35.91.6.253
  worker-ubuntu ansible_host=44.248.37.242
  worker-redhat ansible_host=44.245.7.107
  worker-amazon ansible_user=ec2-user
  worker-amazon ansible_user=ec2-user
  worker-redhat ansible_user=ec2-user
  [servers:vars]
  ansible_python_interpreter=/usr/bin/python3
  ansible_ssh_private_key_file=/home/ubuntu/keys/terra-automate-key
  # ansible_host_key_checking=false -> This is optinal , if you are facing fingerprint then u can use it
```

## 2. Update worker nodes ip in host file 
<img width="1135" height="306" alt="image" src="https://github.com/user-attachments/assets/d57c656e-6443-472f-8ae5-f0407dabcb81" />


