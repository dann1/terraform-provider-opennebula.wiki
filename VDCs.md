# Resource Parameters

The **opennebula_virtual_data_center** resource accepts the following parameters:

| **Parameter**     | **Optional**       | **Description**                                                                                       |
|-------------------|--------------------|-------------------------------------------------------------------------------------------------------|
| **name**                  | Required           | Name of the new VDC                                                                                                                      |                         |
| **group_ids**             | Optional        | List of Group IDs part of the VDC                                                               |
| **zones**                 | Optional         | See Zone parameter table below                                                                    |

## Zones parameters

| **Parameter**        | **Optional**       | **Description**                            |
|----------------------|--------------------|--------------------------------------------|
| **id**               | Optional           | Zone ID from where resource to add in VDC are located (Default: 0)           |
| **host_ids**         | Optional           | List of hosts from Zone ID to add in VDC   |
| **datastore_ids**    | Optional           | List of datastores from Zone ID to add in VDC   |
| **vnet_ids**         | Optional           | List of VNETs from Zone ID to add in VDC   |
| **cluster_ids**         | Optional           | List of clusters from Zone ID to add in VDC   |

# Examples

Create a VDC

```php
resource "opennebula_virtual_data_center" "vdc" { 
    name = "terravdc" 
    group_ids = ["${opennebula_group.group.id}"] 
    delete_on_destruction = true 
    zones = [ { 
        id = 0 
        host_ids = [0, 1] 
        datastore_ids = [0, 1, 2] 
        vnet_ids = ["${opennebula_virtual_network.vnet.id}"] 
        cluster_ids = [0, 100] 
    } ] 
}
```