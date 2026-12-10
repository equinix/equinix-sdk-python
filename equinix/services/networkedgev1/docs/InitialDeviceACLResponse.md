# InitialDeviceACLResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acl_template** | [**DeviceACLDetailsResponse**](DeviceACLDetailsResponse.md) |  | [optional] 
**mgmt_acl_template** | [**DeviceACLDetailsResponse**](DeviceACLDetailsResponse.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.initial_device_acl_response import InitialDeviceACLResponse

# TODO update the JSON string below
json = "{}"
# create an instance of InitialDeviceACLResponse from a JSON string
initial_device_acl_response_instance = InitialDeviceACLResponse.from_json(json)
# print the JSON string representation of the object
print(InitialDeviceACLResponse.to_json())

# convert the object into a dict
initial_device_acl_response_dict = initial_device_acl_response_instance.to_dict()
# create an instance of InitialDeviceACLResponse from a dict
initial_device_acl_response_from_dict = InitialDeviceACLResponse.from_dict(initial_device_acl_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


