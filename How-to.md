# How to use provider

## Install Terraform

If it is not already the case, you need to install Terraform first.
Follow this [link](https://learn.hashicorp.com/terraform/getting-started/install)

**/!\ Note: The provider has been developed and tested with Terraform 0.12**

## Get the code

### Requirements

The code is written in Golang. You must have an environment setup to compile go code.

### Compilation

1. Get the code of the OpenNebula provider.
2. Get provider dependencies (It uses go module now)
`repopath$ go get`

3. Compile:
`repopath$ go build -o terraform-provider-opennebula`

**Warning: this provider is a "Third party" provider. It must follow this [rules](https://www.terraform.io/docs/configuration/providers.html#third-party-plugins) for the binary name.**

## Use it

Now you are ready to use it.
A `terraform init` is required each time you compile a new version of the provider