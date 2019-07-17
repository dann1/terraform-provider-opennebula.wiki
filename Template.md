# Resource Parameters

The **opennebula_template** resource accepts the following parameters:

| **Parameter**     | **Optional**       | **Description**                                                                                       |
|-------------------|--------------------|-------------------------------------------------------------------------------------------------------|
| **name**          | Required           | Name of the new Virtual Machine template                                                                 |
| **template**      | Required           | Contains the TEMPLATE part of the OpenNebula Template object, in Opennebula's XML string format                                                                       |
| **permissions**   | Optional           | Chmod the template, defaults to the UMASK in OpenNebula                                                  |
| **group**         | Optional           | Group name that owns the Template |

# Examples

Create a VM template:

```php
data "template_file" "templatetpl" {
  template = "${file("template-tpl.txt")}"
}

resource "opennebula_template" "mytemplate" {
  name = "mytemplate"
  template = "${data.template_file.templatetpl.rendered}"
  group = "terraform"
  permissions = "660"
}
```

with template file `template-tpl.txt`:
```php
CPU = 1
VCPU = 1
MEMORY = 512
Context =  [ 
  DNS_HOSTNAME = "YES",
  NETWORK = "YES",
  SSH_PUBLIC_KEY = "$USER[SSH_PUBLIC_KEY]"
]
NIC_DEFAULT = [
  MODEL = "virtio-net-pci" ]
OS = [
  ARCH = "x86_64",
  BOOT = "" ]
```