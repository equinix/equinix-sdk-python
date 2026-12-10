# DeviceBackupCreateRequest

Request to create a device backup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_uuid** | **str** | The unique Id of a virtual device. | 
**name** | **str** | The name of backup. | 

## Example

```python
from equinix.services.networkedgev1.models.device_backup_create_request import DeviceBackupCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceBackupCreateRequest from a JSON string
device_backup_create_request_instance = DeviceBackupCreateRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceBackupCreateRequest.to_json())

# convert the object into a dict
device_backup_create_request_dict = device_backup_create_request_instance.to_dict()
# create an instance of DeviceBackupCreateRequest from a dict
device_backup_create_request_from_dict = DeviceBackupCreateRequest.from_dict(device_backup_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


