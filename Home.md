# Terraform Provider for OpenNebula 

This wiki provide details about Data Sources and resources supported by OpenNebula Terraform Provider.
In addition to the README, this wiki adds more details on how to use the provider.

### How to use this provider ?

The provider is official in Terraform. So the only action to do is to install Terraform and that's it. You can use the OpenNebula provider like any other official Provider.

The official repository is now: https://github.com/terraform-providers/terraform-provider-opennebula 

[Directions](How-to) to compile the provider.

### OpenNebula Provider Parameters

The **opennebula** provider has the following required parameters:

| **Parameter** | **Description**                       |
| --------- | --------------------------------- |
| **endpoint**  | URL to the OpenNebula XML-RPC API |
| **username**  | OpenNebula username               |
| **password**  | OpenNebula password OR token      |

## Provider Configuration 

**terraform.tfvars:**
```php
one_endpoint = "http://frontzone:2633/RPC2"
one_username = "USERNAME"
one_password = "PASSWORD OR TOKEN"
```

**terraform.tf:**
```php
variable "one_endpoint" {}
variable "one_username" {}
variable "one_password" {}

provider "opennebula" {
  endpoint = "${var.one_endpoint}"
  username = "${var.one_username}"
  password = "${var.one_password}"
}
```
## Provider Features

### Resource Types:

* [Groups](Groups)
* [Images](Images)
* [Security Groups](Security-Groups)
* [Template](Template)
* [VDCs](VDCs)
* [Virtual Machines](Virtual-Machines)
* [Virtual Networks (VNETs)](Virtual-Networks)

### Data Sources:

* [Groups](Group-Data-Source)
* [Images](Image-Data-Source)
* [Security Groups](Security-Group-Data-Source)
* [Template](Template-Data-Source)
* [Virtual Networks (VNETs)](VNET-Data-Source)
* [VDCs](Vdc-Data-Source)

## Service Example

You can find an [example service here](Example-Service)

