# Resource Parameters

The **opennebula_group** resource accepts the following parameters:

| **Parameter**     | **Optional**       | **Description**                                                                                       |
|-------------------|--------------------|-------------------------------------------------------------------------------------------------------|
| **name**          | Required           | Name of the new group                                                                                                                      |
| **template**      | Required           | Group template content in OpenNebula XML or String format. Used to provide SUSNTONE parameters. |
| **delete_on_destruction** | Optional   | Flag to delete the group on destruction, by default it is set to false                             |
| **admins**        | Optional           | List of Administrator user IDs part of the group                                                               |
| **quotas**        | Optional           | See Quotas parameter table below                                                                    |

## Quotas parameters

**/!\ WARNING: Please note that by default, all values are set to unlimited `-2` (where values are required)**

| **Parameter**        | **Optional**       | **Description**                            |
|----------------------|--------------------|--------------------------------------------|
| **datastore**        | Optional           | See datastore quotas table below           |
| **network**          | Optional           | See network table below                    |
| **image**            | Optional           | See image table below                      |
| **vm**               | Optional           | See                            |

### Datastore quotas parameters:

| **Parameter**        | **Optional**       | **Description**                                           |
|----------------------|--------------------|-----------------------------------------------------------|
| **datastore_id**     | Required           | Datastore ID                                              |
| **images**           | Optional           | Maximum number of Images allowed. Default: unlimited      |
| **size**             | Optional           | Total size in MB allowed on the datastore. Default: unlimited      |

### Network quotas parameters:

| **Parameter**        | **Optional**       | **Description**                                           |
|----------------------|--------------------|-----------------------------------------------------------|
| **network_id**       | Required           | Network ID                                                |
| **leases**           | Optional           | Maximum number of leases allowed. Default: unlimited      |

### Image quotas parameters:

| **Parameter**        | **Optional**       | **Description**                                           |
|----------------------|--------------------|-----------------------------------------------------------|
| **image_id**         | Required           | Image ID                                                |
| **running_vms**      | Optional           | Maximum number of running VMs allowed for this image. Default: unlimited      |

### VM quotas parameters:

| **Parameter**        | **Optional**       | **Description**                                           |
|----------------------|--------------------|-----------------------------------------------------------|
| **cpu**              | Optional           | Maximum number of CPU allowed (in total). Default: unlimited                                               |
| **memory**           | Optional           | Maximum memory (MB) allowed (in total). Default: unlimited      |
| **vms**              | Optional           | Maximum number of VMs allowed. Default: unlimited                                    |
| **running_cpu**      | Optional           | Number of running CPUs allowed. Default: unlimited                                    |
| **running_memory**   | Optional           | Number of running memory (MB) allowed. Default: unlimited                                    |
| **running_vms**      | Optional           | Number of running VMs allowed. Default: unlimited                                    |
| **system_disk_size** | Optional           | Maximum SYSTEM disk size (MB) allowed. Default: unlimited                                    |

# Examples

Create a group with some quotas

```php
data "template_file" "grptpl" {
  template = "${file("group_template.txt")}"
}

resource "opennebula_group" "group" {
    name = "terraform"
    template = "${data.template_file.grptpl.rendered}"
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
```

with `group_template.txt` file with Sunstone information:
```php
SUNSTONE = [
  DEFAULT_VIEW = "cloud",
  GROUP_ADMIN_DEFAULT_VIEW = "groupadmin",
  GROUP_ADMIN_VIEWS = "cloud,groupadmin",
  VIEWS = "cloud"
]
```