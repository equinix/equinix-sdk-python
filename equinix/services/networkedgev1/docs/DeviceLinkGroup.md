# DeviceLinkGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique Id of the linked group. | [optional] 
**group_name** | **str** | The name of the linked group | [optional] 
**subnet** | **str** | Subnet of the link group. | [optional] 
**redundancy_type** | [**DeviceLinkGroupRedundancyType**](DeviceLinkGroupRedundancyType.md) |  | [optional] 
**status** | [**DeviceLinkGroupStatus**](DeviceLinkGroupStatus.md) |  | [optional] 
**created_by** | **str** | Created by username. | [optional] 
**created_date_time** | **datetime** | Created date. | [optional] 
**last_updated_by** | **str** | Last updated by user | [optional] 
**last_updated_date_time** | **datetime** | Last updated date | [optional] 
**metro_links** | [**List[LinkInfoResponse]**](LinkInfoResponse.md) | An array of links between metros. | [optional] 
**link_devices** | [**List[LinkDeviceResponse]**](LinkDeviceResponse.md) | An array of metros and the devices in the metros belonging to the group. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_link_group import DeviceLinkGroup

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceLinkGroup from a JSON string
device_link_group_instance = DeviceLinkGroup.from_json(json)
# print the JSON string representation of the object
print(DeviceLinkGroup.to_json())

# convert the object into a dict
device_link_group_dict = device_link_group_instance.to_dict()
# create an instance of DeviceLinkGroup from a dict
device_link_group_from_dict = DeviceLinkGroup.from_dict(device_link_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


