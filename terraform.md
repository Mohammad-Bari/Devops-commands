# Terraform Topics & Commands

## Terraform Installation(Linux) :
Documentation: https://developer.hashicorp.com/terraform/install

```powershell
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install terraform
```


## Terraform command :
```powershell
1. terraform init
```
```powershell
2. terraform plan
```
```powershell
3. terraform apply
```
```powershell
4. terraform destroy
```

## Destroy specific resource 
```powershell
terraform destroy -target=resource_type.resource_name (locl_file.my_file)
```
