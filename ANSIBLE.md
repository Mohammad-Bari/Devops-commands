
# Ansible-Commands

Github - https://github.com/TrainWithShubham/ansible-in-one-shot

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
```
<img width="1179" height="295" alt="image" src="https://github.com/user-attachments/assets/91dfe98a-5760-4e2c-98ff-4341b9457814" />


## 4. Roles in Ansible
```powershell
ansible-galaxy init role/docker
```
<img width="1609" height="536" alt="image" src="https://github.com/user-attachments/assets/b968df49-49ae-4497-b497-66442582daad" />

## 5. roles folder structure

## Ansible Role Directory Structure

| Directory / File | Purpose | Example |
|---|---|---|
| `README.md` | Contains documentation about the role, its usage, and configuration. | Installation steps and role execution instructions. |
| `defaults/` | Stores default variables with the lowest variable priority. | `main.yml` - `docker_version: latest` |
| `files/` | Stores static files that Ansible copies to managed nodes. | `docker-compose.yml`, `index.html` |
| `handlers/` | Contains tasks that execute only when notified by another task. | Restart Docker when its configuration changes. |
| `meta/` | Stores role metadata and dependencies on other roles. | Define a dependency on the `common` role. |
| `tasks/` | Contains the main automation tasks executed by the role. | Install Docker, start services, create users. |
| `templates/` | Stores Jinja2 templates used to generate dynamic configuration files. | `nginx.conf.j2` |
| `tests/` | Contains inventory files and playbooks used to test the role. | `inventory`, `test.yml` |
| `vars/` | Stores role variables with higher priority than `defaults/`. | `main.yml` - `docker_package: docker-ce` |

## Quick Reference

| Directory | Remember As |
|---|---|
| `defaults/` | Default values |
| `files/` | Static files |
| `handlers/` | Triggered tasks |
| `meta/` | Dependencies and metadata |
| `tasks/` | Actual automation work |
| `templates/` | Dynamic configuration files |
| `tests/` | Testing |
| `vars/` | Role variables |
| `README.md` | Documentation |

<img width="868" height="613" alt="image" src="https://github.com/user-attachments/assets/07e87190-74e8-414e-9d24-2e21c4bd3e7f" />



## 4. Template.tpl
```powershell
[servers]
%{name} ansible_host= { IP }
%{name} ansible_user= { username }
[all:vars]
ansible_ssh_private_key_file= { ssh_key_file_}
ansible_python_interpreter= { python_version
ansible_host_key_checking=false
```
 







