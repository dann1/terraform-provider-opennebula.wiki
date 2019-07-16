# Overview

This is an example of a simple service which can be created with OpenNebula. It will provision the following:

* 1x Group owner of the infrastructure
* 1x Security Group with a simple ruleset to allow SSH and ICMP
* 1x Virtual Network reserved from a master Virtual Network, setup to use the above created Security Group
* 1x Image from the Marketplace
* 3x VMs using the above Image, VNET and Security Groups

# How to Use

1)  If you haven't already, install Terraform and install the OpenNebula plugin: cf:[How-to](How-to)

2)  Make a new directory and create the files as described below:

**terraform.tfvars**
```php
#API URL and OpenNebula credentials
one_endpoint = "http://opennebula:2633/RPC2"
one_username = "OPENNEBULA_USERNAME"
one_password = "OPENNEBULA_PASSWORD"

#How many VMs to create
vm_count = 3

#VNET name
master_vnet="VNET NAME"

#Datastore to store the image in
datastore_id=103

#Name and URL of the gold image to download
gold_image_name="Ubuntu 18.04"
gold_image_url="http://marketplace.opennebula.org/appliance/ca5c3632-359a-429c-ac5b-b86178ee2390/download/0"
```

**terraform.tf**
```php
variable "one_endpoint" {
  default = "http://localhost:2633/RPC2"
}
variable "one_username" {}
variable "one_password" {}

variable "vm_count" {
  default = 1
}

variable "master_vnet" {}
variable "datastore_id" {}
variable "gold_image_url" {}
variable "gold_image_name" {}

provider "opennebula" {
  endpoint = "${var.one_endpoint}"
  username = "${var.one_username}"
  password = "${var.one_password}"
}

#Load the cloud-init user-data from a file cloud-init.yaml
data "template_file" "cloudinit" {
  template = "${file("cloud-init.yaml")}"
}

# Load Group template with Sunstone info
data "template_file" "grptpl" { 
    template = "${file("group_template.txt")}" 
} 

# Create the group
resource "opennebula_group" "group" { 
    name = "terraform" 
    description = "${data.template_file.grptpl.rendered}" 
    delete_on_destruction = true 
    quotas { 
        datastore = [{ 
            datastore_id = 1 
            images = 3 
            size = 10000 
        }] 
        vm { 
            cpu = 3 
            running_cpu = 3 
            memory = 2048 
            running_memory = 2048 
        } 
    } 
} 


#Create a VNET using $vm_count
resource "opennebula_virtual_network" "vnet" { 
    name = "${var.master_vnet}" 
    permissions = "660" 
    gid = "${opennebula_group.group.id}" 
    bridge = "minionebr" 
    physical_device = "" 
    type = "fw" 
    mtu = 1500 
    ip_size = ${var.vm_count} 
    ip_start = "172.16.100.101" 
    dns = "172.16.100.1" 
    gateway = "172.16.100.1" 
    security_groups = [ "${opennebula_security_group.baseruleset.id}"] 
    clusters = [{ 
        id = 0 
    }] 
} 


#Create basic VMs using the image and vnet we're reserving, along with our cloud-init user-data
resource "opennebula_virtual_machine" "demo" {
  count = "${var.vm_count}"
  name = "tfdemo${count.index + 1}"

  cpu = 0.5
  vcpu = 1
  memory = 1024
  group =  "${opennebula_group.group.name}"

  context {
    TERRAFORM = "is awesome"
    HOSTNAME = "$NAME"
    NETWORK = "YES"
    USER_DATA = "${data.template_file.cloudinit.rendered}"
  }

  graphics {
    listen="0.0.0.0"
    type="vnc"
  }

  disk {
    image_id = "${opennebula_image.goldimage.id}"
  }

  nic {
    model = "virtio-pci-net"
    network_id = "${opennebula_virtual_network.vnet.id}"
  }
}

#A basic Security Group which will allow port 22 and ICMP in and all protocols out
resource "opennebula_security_group" "baseruleset" {
    name = "terrasec"
    description = "my description"
    rule {
        protocol = "ALL"
        rule_type = "OUTBOUND"
    }
    rule {
        protocol = "TCP"
        rule_type = "INBOUND"
        range = "22"
    }
    rule {
        protocol = "ICMP"
        rule_type = "INBOUND"
    }
    gid =  "${opennebula_group.group.id}"
}

#Download the gold image to the datastore
resource "opennebula_image" "goldimage" {
    name = "${var.gold_image_name}"
    description = "Terraform image"
    datastore_id = "${var.datastore_id}"
    persistent = false
    path = "${var.gold_image_url}"
    dev_prefix = "vd"
    driver = "qcow2"
    gid =  "${opennebula_group.group.id}"
}

#Print out the IP addresses that OpenNebula assigned to our VMs
output "vm_ips" {
  value = "${join(",",opennebula_virtual_machine.demo.*.ip)}"
}
```

**cloud-init.yaml**
```yaml
#cloud-config
users:
  - name: demo
    groups: sudo
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh-authorized-keys:
      - ssh-rsa key goes here
runcmd:
  - touch /tmp/demo.txt
```

**group_template.txt**
```xml
SUNSTONE = [ 
  DEFAULT_VIEW = "cloud", 
  GROUP_ADMIN_DEFAULT_VIEW = "groupadmin", 
  GROUP_ADMIN_VIEWS = "cloud,groupadmin", 
  VIEWS = "cloud" 
] 
```

3)  Initialize the Terraform plugins and test the configuration:
```bash
terraform init
terraform plan
```

4)  If there are no errors, apply the changes:
```bash
terraform apply
```

5)  At this point the VMs should be accessible if all went well.

6)  When you are done, delete the VMs:
```bash
terraform destroy
```
