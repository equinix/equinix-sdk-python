# DeviceRebootResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_uuid** | **str** | Unique Id of the device. | [optional] 
**status** | [**DeviceRebootResponseStatus**](DeviceRebootResponseStatus.md) |  | [optional] 
**requested_by** | **str** | Requested by | [optional] 
**requested_date_time** | **datetime** | Requested date | [optional] 
**completiond_date_time** | **datetime** | Completion date | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_reboot_response import DeviceRebootResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceRebootResponse from a JSON string
device_reboot_response_instance = DeviceRebootResponse.from_json(json)
# print the JSON string representation of the object
print(DeviceRebootResponse.to_json())

# convert the object into a dict
device_reboot_response_dict = device_reboot_response_instance.to_dict()
# create an instance of DeviceRebootResponse from a dict
device_reboot_response_from_dict = DeviceRebootResponse.from_dict(device_reboot_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


