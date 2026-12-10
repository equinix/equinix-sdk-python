# DeviceLinkGroupResponse

Response containing device link group UUID

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique ID of the device link group | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_link_group_response import DeviceLinkGroupResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceLinkGroupResponse from a JSON string
device_link_group_response_instance = DeviceLinkGroupResponse.from_json(json)
# print the JSON string representation of the object
print(DeviceLinkGroupResponse.to_json())

# convert the object into a dict
device_link_group_response_dict = device_link_group_response_instance.to_dict()
# create an instance of DeviceLinkGroupResponse from a dict
device_link_group_response_from_dict = DeviceLinkGroupResponse.from_dict(device_link_group_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


