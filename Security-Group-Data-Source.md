# Parameters
The **opennebula_security_group** data source can be used to get the ID of an Security Group which is not managed by Terraform. It accepts only the following parameter:

| Parameter | Optional       | Description                        |
|-----------|----------------|------------------------------------|
| name      | Required       | Name of the Security Group to find |

# Example
```php
data "opennebula_security_group" "ExistingSecGroup" {
  name = "My_Service_SecGroup"
}
 
#Usage in a VNET resource
resource "opennebula_virtual_network" "demo" {
  security_groups = ["${data.opennebula_security_group.ExistingSecGroup.id}"]
}
```
