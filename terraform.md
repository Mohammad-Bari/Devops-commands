# Terraform Topics & Commands

## Terraform Installation(Linux) :
Documentation: https://developer.hashicorp.com/terraform/install

```powershell
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update && sudo apt install terraform
```


## Terraform command :

TWS- https://github.com/LondheShubham153/terraform-for-devops/blob/main/ec2.tf
```powershell
1. terraform init
```
```powershell
2. terraform validate
```
```powershell
3. terraform plan
```
```powershell
4. terraform apply OR terraform apply -auto--approve

```
```powershell
5. terraform destroy
```

## Destroy specific resource 
```powershell
terraform destroy -target=resource_type.resource_name (locl_file.my_file)
```

## Format Terraform code
```powershell
terraform fmt
```

## Creating profile
```powershell
aws login --profile prod
```


## Terraform State List
### It will show the state of all resources
```powershell
Terraform State List
```

## Specific resource State
### It will show Specific resource State
```powershell
Terraform State <State Name of the resource>
```




