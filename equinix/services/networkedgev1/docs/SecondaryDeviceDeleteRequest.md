# SecondaryDeviceDeleteRequest

Request to delete a secondary virtual device

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deactivation_key** | **str** | Object that holds the secondary deactivation key for a redundant device. If you do not provide a deactivation key for a Palo Alto BYOL device, you must contact your vendor to release the license. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.secondary_device_delete_request import SecondaryDeviceDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SecondaryDeviceDeleteRequest from a JSON string
secondary_device_delete_request_instance = SecondaryDeviceDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(SecondaryDeviceDeleteRequest.to_json())

# convert the object into a dict
secondary_device_delete_request_dict = secondary_device_delete_request_instance.to_dict()
# create an instance of SecondaryDeviceDeleteRequest from a dict
secondary_device_delete_request_from_dict = SecondaryDeviceDeleteRequest.from_dict(secondary_device_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


