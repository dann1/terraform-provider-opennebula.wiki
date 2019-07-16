# Resource Parameters

The **opennebula_virtual_network** resource accepts the following parameters:

| **Parameter**        | **Optional**       | **Description**                                                                      |
|----------------------|--------------------|--------------------------------------------------------------------------------------|
| **name**             | Required           | Name of the new virtual machine                                                      |
| **permissions**      | Optional           | Chmod the VNET, defaults to the UMASK in OpenNebula                                  |
| **description**      | Optional           | Description for the image (shows up in Sunstone)                                     |
| **reservation_vnet** | Optional           | Create a reservation VNET from this parent VNET ID. **Conflicts with Parameters after `security_groups`**                                  |
| **reservation_size** | Optional           | When creating a VNET reservation, request this many IPs from the parent VNET. **Conflicts with Parameters after `security_groups`**        |
| **security_groups**  | Optional           | Array of Security Group IDs which can be applied to the VNET and VMs created from it |
| **bridge**           | Optional           | Name of the bridge interface to which the VNET should be associated. **Conflicts with `reservation_vnet` and `reservation_size`** |
| **physical_device**  | Optional           | Name of the physical device interface to which the VNET should be associated. **Conflicts with `reservation_vnet` and `reservation_size`** |
| **type**             | Optional           | VNET type: `dummy`, `bridge`, `fw`, `ebtables`, 802.1Q`, `vxlan`, `ovswitch`. **Conflicts with `reservation_vnet` and `reservation_size`** |
| **clusters**         | Optional           | List of clusters IDs where to apply the VNET. If not set it uses the default cluster. **Conflicts with `reservation_vnet` and `reservation_size`** |
| **vlan_id**          | Optional           | VLAN ID. Only if `type` is: `802.1Q`, `vxlan` or `ovswitch`. **Conflicts with `reservation_vnet`, `reservation_size` and `automatic_vlan_id`** |
| **automatic_vlan_id** | Optional          | If set, let OpenNebula to attribute the VLAN ID. **Conflicts with `reservation_vnet`, `reservation_size` and `vlan_id`** |
| **mtu**              | Optional           | VNET MTU (default: 1500). **Conflicts with `reservation_vnet` and `reservation_size`** |
| **guest_mtu**              | Optional           | VNET MTU (default: 1500). **Conflicts with `reservation_vnet` and `reservation_size`** |
| **gateway**          | Optional           | Gateway IP (if needed). **Conflicts with `reservation_vnet` and `reservation_size`** |
| **network_mask**     | Optional           | Network_mask (if needed). **Conflicts with `reservation_vnet` and `reservation_size`** |
| **dns**              | Optional           | DNS IP (if needed). **Conflicts with `reservation_vnet` and `reservation_size`** |
| **ar**             | Optional           | List of Address Ranges to be part of the Virtual Network (See table below for AR configuration). **Conflicts with `reservation_vnet` and `reservation_size`** |
| **hold_size**        | Optional           | Carve a network reservation of this size from the reservation starting from `ip_hold`. **Conflicts with `reservation_vnet` and `reservation_size`** |
| **ip_hold**         | Optional           | Start IP of the range to be held. **Conflicts with `reservation_vnet` and `reservation_size`** |
| **group**            | Optional           | Group name that owns the VNET.| 


### Address Range parameters :

| **Parameter**        | **Optional**       | **Description**                            |
|----------------------|--------------------|--------------------------------------------|
| **ar_type**         | Optional           | Address Range Type from one of these: "IP4", "IP6", "IP6_STATIC", "IP4_6", "IP4_6_STATIC", "ETHER" |
| **ip4**         | Optional           | Start IPv4 of the range to be allocated (Required if IP4 or IP4_6). |
| **size**          | Optional           | Size of the Address Range to be allocated. |
| **ip6**         | Optional           | Start IPv6 of the range to be allocated (Required if IP6_STATIC or IP4_6_STATIC) |
| **mac**         | Optional           | SStart MAC of the range to be allocated |
| **global_prefix**         | Optional           | Global prefix for IP6 or IP4_6 |
| **ula_prefix**         | Optional           | ULA prefix for IP6 or IP4_6 |
| **prefix_length**         | Optional           | Prefix lenght Only needed for IP6_STATIC or IP4_6_STATIC |

# Examples

## Reservation VNET

Allocate a new VNET from the parent VNET 394 and apply 3 security groups to it (which are also managed by Terraform).
```php
resource "opennebula_virtual_network" "reservation" {
    name = "terravnetres"
    description = "my terraform vnet"
    reservation_vnet = 394
    reservation_size = 5
    security_groups = ["${opennebula_security_group.mysecgroup.id}","${opennebula_security_group.mysecgroup2.id}","${opennebula_security_group.mysecgroup3.id}"]
}
```

## VNET creation

Create a new VNET:
```php
resource "opennebula_virtual_network" "vnet" { 
    name = "tarravnet" 
    permissions = "660" 
    group = "${opennebula_group.group.name}" 
    bridge = "br0" 
    physical_device = "eth0" 
    type = "fw"                                                          
    mtu = 1500 
    ar = [ {
         ar_type = "IP4",
         size = 16 
         ip4 = "172.16.100.101" 
    } ]
    dns = "172.16.100.1" 
    gateway = "172.16.100.1"                                             
    security_groups = [ "${opennebula_security_group.ssh.id}"] 
    clusters = [{  
        id = 0 
    }] 
} 
```

# Importing an Existing VNET

To import an existing VNET #1234 into Terraform, add this declaration to your .tf file (don't specify the reservation_size):
```php
resource "opennebula_virtual_network" "importtest" {
    name = "importedvnet"
    reservation_vnet = 394
    # Security group "0" allows open access
    security_groups = ["0"]
}
```

And then you would execute:
```
terraform import opennebula_virtual_network.importtest 1234
```

And verify that Terraform doesn't want to make any changes (adjusting as necessary):
```
terraform plan
```