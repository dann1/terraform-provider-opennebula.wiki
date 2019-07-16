# Resource Parameters

The **opennebula_virtual_machine** resource accepts the following parameters:

| **Parameter**     | **Optional**       | **Description**                                                                                       |
|-------------------|--------------------|-------------------------------------------------------------------------------------------------------|
| **name**          | Optional           | Name of the new virtual machine (default: templatename-<vmid>)                                                                 |
| **instance**          | computed           | Name of the new virtual machine instance created on the cluster                                                                       |
| **permissions**   | Optional           | Chmod the image, defaults to the UMASK in OpenNebula                                                  |
| **template_id**   | Optional           | Create the VM from this OpenNebula template ID |
| **pending**       | Optional           | Pending state during VM creation (default: false) |
| **cpu**           | Optional           | Amount of CPU shares assigned to the VM. **Mandatory if `template_id` is not set**                                                             |
| **vcpu**          | Optional           | Number of CPU cores presented to the VM                                                               |
| **memory**        | Optional           | Amount of RAM assigned to the VM in MB. **Mandatory if `template_id` is not set**                                                                |
| **context**       | Optional           | Array of free form key=value pairs, rendered and added to the CONTEXT variables for the VM, recommended to include at a minimum: NETWORK = "YES" and SET_HOSTNAME = "$NAME" |
| **graphics**      | Optional           | See Graphics parameter table below                                                                    |
| **os**            | Optional           | See OS parameter table below                                                                          |
| **disk**          | Optional           | Can be specified multiple times to attach several disks, see Disk parameter table below               |
| **nic**           | Optional           | Can be specified multiple times to attach several NICs, see NIC parameter table below                 |
| **group**         | Optional           | Group name that owns the VM |

**Please note!** While some parameters are optional (eg nic), if you add this you are required to define the required parameters from the table below. If you don't define it, the OpenNebula defaults will be used which are generally acceptable.

### Graphics parameters:

| **Parameter**        | **Optional**       | **Description**                            |
|----------------------|--------------------|--------------------------------------------|
| **type**             | Optional           | Generally set to VNC                       |
| **listen**           | Optional           | Should be set to 0.0.0.0 if defined        |
| **port**             | Optional           | Port to listen to                          |
| **keymap**           | Optional           | Keyboard mapping                           |

### OS parameters:

| **Parameter**        | **Optional**       | **Description**                                           |
|----------------------|--------------------|-----------------------------------------------------------|
| **arch**             | Required           | Should be set to x86_64 if defined                        |
| **boot**             | Optional           | Should generally be set to disk0 to boot from the OS disk |

### Disk parameters:

| **Parameter**        | **Optional**       | **Description**                                                                    |
|----------------------|--------------------|------------------------------------------------------------------------------------|
| **image_id**         | Required           | ID number of the image to attach to the VM                                         |
| **size**             | Optional           | Resize the disk to this amount (in MB)                                             |
| **target**           | Optional           | Generally set to "vda" for the OS disk (Depends on the `dev_prefix`                                             |
| **driver**           | Optional           | Generally set to qcow2 for OS disks on NFS and raw for persistent datablock images |

### NIC parameters:

| **Parameter**        | **Optional**       | **Description**                                                            |
|----------------------|--------------------|----------------------------------------------------------------------------|
| **ip**               | Optional           | IP of the Virtual Machine on the Network                            |
| **mac**              | Optional           | MAC of the Virtual Machine on the Network                            |
| **model**            | Optional           | Generally should be set to "virtio-pci-net" if defined                             |
| **network_id**       | Required           | VNET ID to attach the NIC to                                               |
| **ip**               | Optional           | Make OpenNebula assign this IP to the VM if it's available in the VNET. VM will fail to create if this IP is unavailable. |
| **physical_device**       | Optional           | Physical device hosting the Virtual Network                                             |
| **security_groups**  | Optional           | List of Security Group ID numbers to apply on top of the ones in the VNET  |

# Examples

Create 2 basic VMs attached to a security group and image:

```php
data "template_file" "cloudinit" {
  template = "${file("cloud-init.yaml")}"
}

resource "opennebula_virtual_machine" "demo" {
  count = 2
  name = "tfdemovm"
  cpu = 1
  vcpu = 1
  memory = 1024
  group = "terraform"
  permissions = "660"
  
  context {
    NETWORK = "YES"
    HOSTNAME = "$NAME"
    USER_DATA = "${data.template_file.cloudinit.rendered}"
  }
  
  graphics {
    type = "VNC"
    listen = "0.0.0.0"
    keymap = "fr"
  }
  
  os {
    arch = "x86_64"
    boot = "disk0"
  }
  
  disk {
    image_id = "${opennebula_image.osimage.id}"
    size = 10000
    target = "vda"
    driver = "qcow2"
  }
  
  nic {
    model = "virtio-pci-net"
    network_id = "${var.vnetid}"
    security_groups = ["${opennebula_security_group.mysecgroup.id}"]
  }
}
 
output "vm_ips" {
  value = "${join(",",opennebula_virtual_machine.demo.*.ip)}"
}
```