# Provisioning an Azure Virtual Network with Terraform

## Objective

Define an Azure virtual network and subnet declaratively with Terraform, initialize the working directory, and apply the configuration to create the resources in East US.

## Resources Created

- Virtual network `myVNet` in East US with address space `10.0.0.0/16`
- Subnet `mySubnet` with address prefix `10.0.1.0/24`
- Terraform configuration in `main.tf` using the `azurerm` provider version 3.0.0

## Implementation

### 1. Write the Terraform configuration

Wrote `main.tf` with the `azurerm` provider, a virtual network resource for `myVNet` with address space `10.0.0.0/16` in East US, and a subnet resource for `mySubnet` with address prefix `10.0.1.0/24`.

![Terraform configuration](images/01-terraform-configuration.png)

### 2. Initialize Terraform

Ran `terraform init` in Azure Cloud Shell to download the `azurerm` provider and prepare the working directory.

![Terraform init](images/02-terraform-init.png)

### 3. Apply the configuration

Ran `terraform apply` and approved the execution plan, which created the virtual network and subnet.

![Terraform apply](images/03-terraform-apply.png)

![Terraform apply output](images/04-terraform-apply-output.png)

## Validation

The apply output showed a plan of 2 to add, 0 to change, and 0 to destroy, and finished with Apply complete and 2 resources added. The resource group in the Azure Portal showed `myVNet` created in East US.

![Resource group resources](images/05-resource-group-resources.png)

## Key Learnings

- Writing Terraform configuration for Azure virtual networks and subnets
- Configuring the `azurerm` provider
- Initializing a Terraform working directory with `terraform init`
- Reviewing and approving a Terraform execution plan with `terraform apply`
- Verifying provisioned resources in the Azure Portal
