# VirtualDeviceDeleteRequest

Request to delete a virtual device

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deactivation_key** | **str** | If you do not provide a deactivation key for a Palo Alto BYOL device, you must contact your vendor to release the license. | [optional] 
**secondary** | [**SecondaryDeviceDeleteRequest**](SecondaryDeviceDeleteRequest.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.virtual_device_delete_request import VirtualDeviceDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualDeviceDeleteRequest from a JSON string
virtual_device_delete_request_instance = VirtualDeviceDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(VirtualDeviceDeleteRequest.to_json())

# convert the object into a dict
virtual_device_delete_request_dict = virtual_device_delete_request_instance.to_dict()
# create an instance of VirtualDeviceDeleteRequest from a dict
virtual_device_delete_request_from_dict = VirtualDeviceDeleteRequest.from_dict(virtual_device_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


