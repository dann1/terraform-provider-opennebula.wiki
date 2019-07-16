# Parameters
The **opennebula_group** data source can be used to get the ID of a Group which is not managed by Terraform. It accepts only the following parameter:

| Parameter | Optional       | Description                        |
|-----------|----------------|------------------------------------|
| name      | Required       | Name of the Group to find |

# Example
```php
data "opennebula_group" "ExistingGroup" {
  name = "My_Service_Group"
}
 
#Usage in a VNET resource
resource "opennebula_virtual_network" "demo" {
  group = ["${data.opennebula_secgroup.ExistingGroup.name}"]
}
```
