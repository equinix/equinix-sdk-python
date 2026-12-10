# VirtualDeviceCreateResponse

Response for virtual device creation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Unique ID of the created virtual device | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_create_response import VirtualDeviceCreateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceCreateResponse from a JSON string
virtual_device_create_response_instance = VirtualDeviceCreateResponse.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceCreateResponse.to_json())

# convert the object into a dict
virtual_device_create_response_dict = virtual_device_create_response_instance.to_dict()
# create an instance of VirtualDeviceCreateResponse from a dict
virtual_device_create_response_from_dict = VirtualDeviceCreateResponse.from_dict(virtual_device_create_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


