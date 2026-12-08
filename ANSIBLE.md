
# Ansible-Commands

## 1. Install Ansible
```powershell
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible

```
## 2. change hosts file permission
<img width="1135" height="306" alt="image" src="https://github.com/user-attachments/assets/d57c656e-6443-472f-8ae5-f0407dabcb81" />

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

## 3. Run ansible ping command
```powershell
ansible servers -m ping
```

## 4. Ansible Adhoc commands:
- Update worker nodes packages:
```powershell
ansible servers -a "sudo apt update"

Single worker node update
ansible Worker-Ubuntu-Server -a "sudo apt update"
```
- Check utilization:
```powershell
ansible servers -a "free -h"
ansible servers -a "df -h"
```


## 3. secrets encription (vault)
```powershell
ansible-vault encrypt secrets.yml --vault-password-file vault_password.txt
<img width="1111" height="250" alt="image" src="https://github.com/user-attachments/assets/f7934ca9-ffd2-43a3-b1be-73157cb78448" />

```





