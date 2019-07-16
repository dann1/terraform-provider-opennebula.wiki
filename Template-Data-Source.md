# Parameters
The **opennebula_template** data source can be used to get the ID (or any other field) of a Virtual Machine Template which is not managed by Terraform. It accepts only the following parameter:

| Parameter | Optional       | Description                        |
|-----------|----------------|------------------------------------|
| name      | Required       | Name of the Template to get        |

# Example
```php
data "opennebula_template" "ExistingTemplate" {
  name = "My_Template"
}
 
```