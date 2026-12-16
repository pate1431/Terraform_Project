# Project_1

Terraform configuration that provisions Azure and AWS resources.

## Prerequisites

- Terraform CLI. The required CLI version is not specified in the repository; TODO: document and verify a supported Terraform version.
- Terraform provider `hashicorp/azurerm` 3.42.0.
- Terraform provider `hashicorp/aws` compatible with `~> 4.0`.
- An SSH public key at `~/.ssh/id_rsa.pub`, as referenced by `main.tf`.
- Configured Azure and AWS provider credentials. TODO: document the credential method and environment variable names used by this project.

## Install

From the repository folder:

```sh
terraform init
```

The repository does not include a dependency lock file or install script. TODO: generate and commit a lock file and verify the provider downloads.

## Run

Review and apply the configuration:

```sh
terraform fmt -check -recursive
terraform validate
terraform plan
terraform apply
```

Remove the managed resources with:

```sh
terraform destroy
```

The AWS provider region is `us-east-1`; the Azure resource group location defaults to `canada-central`. Azure and AWS credentials must be available before these commands are run.

## Usage

The configuration uses defaults declared in `variable.tf`, so it can be initialized and applied without command-line overrides:

```sh
terraform init
terraform apply
```

To override a variable from the command line, pass `-var` with the variable name and value. For example:

```sh
terraform apply -var="resourceGrpLocation=canada-central"
```

The `aws-azure-public-ip` output is declared in `output.tf` with `azurerm_linux_virtual_machine.example.public_ip_address`. TODO: verify whether the VM has public IP configuration and that the output value is available.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `fellowUser` | `["meet", "vedant", "harshil", "ruju"]` | Names for AWS IAM users |
| `buscketName` | `"bucketNo"` | Base value for AWS S3 bucket resources |
| `resourceGrpName` | `"resourceGrpMain"` | Azure resource group name |
| `resourceGrpLocation` | `"canada-central"` | Azure resource group location |
| `virtualNetworkName` | `"virtualNetworkOne"` | Azure virtual network name |
| `storageAccName` | `"storageaccountone"` | Azure storage account name |
| `storageAccTier` | `"Standard"` | Azure storage account tier |
| `storageAccReplication` | `"LRS"` | Azure storage account replication type |
| `subnetName` | `"internal"` | Azure subnet name |
| `networkInterfaceName` | `"projectnetworkinterface"` | Azure network interface name |
| `virtualMachinemName` | `"projectmachine"` | Azure Linux virtual machine name |

AWS resources use the `us-east-1` region in `providers.tf`.

## Architecture

`main.tf` creates the following resources:

- Azure AD users:
  - One user with password-change required
  - One additional user
- Four AWS IAM users using `for_each`
- Two AWS S3 bucket resources using `count`
- One Azure resource group
- One Azure storage account
- One Azure virtual network
- One Azure subnet
- One Azure network interface
- One Azure Linux virtual machine using the `Canonical` `UbuntuServer` image, `16.04-LTS` SKU, size `Standard_F2`, and the SSH public key from `~/.ssh/id_rsa.pub`

Provider configuration is in `providers.tf`; variable declarations and defaults are in `variable.tf`; and the VM public IP output is in `output.tf`.

## Tests

TODO: No test files or Terraform test framework configuration are present in the repository. Add or document the project's test command.

## Deployment

Use `terraform plan` to review changes and `terraform apply` to create or update the resources. Use `terraform destroy` to remove them. TODO: verify whether separate environments or a CI/CD deployment workflow are required.

## License

TODO: No license file or license declaration is present in the repository.
