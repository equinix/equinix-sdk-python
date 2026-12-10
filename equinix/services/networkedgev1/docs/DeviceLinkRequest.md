# DeviceLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_name** | **str** | Group name. | 
**subnet** | **str** | Subnet of the link group. | 
**redundancy_type** | [**DeviceLinkRequestRedundancyType**](DeviceLinkRequestRedundancyType.md) |  | [optional] 
**link_devices** | [**List[LinkDeviceInfo]**](LinkDeviceInfo.md) | An array of devices to link. | [optional] 
**metro_links** | [**List[LinkInfo]**](LinkInfo.md) | An array of links. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_link_request import DeviceLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceLinkRequest from a JSON string
device_link_request_instance = DeviceLinkRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceLinkRequest.to_json())

# convert the object into a dict
device_link_request_dict = device_link_request_instance.to_dict()
# create an instance of DeviceLinkRequest from a dict
device_link_request_from_dict = DeviceLinkRequest.from_dict(device_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


