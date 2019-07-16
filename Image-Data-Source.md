# Parameters
The **opennebula_image** data source can be used to get the ID of an Image which is not managed by Terraform. It accepts only the following parameter:

| **Parameter** | **Optional**       | **Description**               |
|-----------|----------------|---------------------------|
| **name**      | Required       | Name of the Image to find |

# Example
```php
data "opennebula_image" "ExistingImage" {
  name = "My_Important_Image"
}
 
#Usage in a VM resource
resource "opennebula_virtual_machine" "demo" {
  disk {
    image_id = "${data.opennebula_image.ExistingImage.id}"
  }
}
```
