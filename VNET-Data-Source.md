# Parameters
The **opennebula_virtual_network** data source can be used to get the ID of an VNET which is not managed by Terraform. It accepts only the following parameter:

| Parameter | Optional       | Description              |
|-----------|----------------|--------------------------|
| **name**      | Required       | Name of the VNET to find |

# Example
```php
data "opennebula_virtual_network" "ExistingVnet" {
  name = "My_Service_VNET"
}
```
 
# Usage in a VM resource
```
resource "opennebula_virtual_machine" "demo" {
  nic {
    network_id = "${data.opennebula_virtual_network.ExistingVnet.id}"
  }
}
```