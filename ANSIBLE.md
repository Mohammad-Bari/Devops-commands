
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
```


## 2. Update worker nodes ip in host file 
<img width="1135" height="306" alt="image" src="https://github.com/user-attachments/assets/d57c656e-6443-472f-8ae5-f0407dabcb81" />


