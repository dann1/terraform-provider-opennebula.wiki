# Parameters
The **opennebula_virtual_data_center** data source can be used to get the ID of a VDC which is not managed by Terraform. It accepts only the following parameter:

| Parameter | Optional       | Description                        |
|-----------|----------------|------------------------------------|
| name      | Required       | Name of the VDC to find            |

# Example
```php
data "opennebula_virtual_data_center" "ExistingVDC" {
  name = "My_Service_VDC"
}
 
```
