# DeviceBackupUpdateRequest

Request to update a device backup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of backup. | 

## Example

```python
from equinix.services.networkedgev1.models.device_backup_update_request import DeviceBackupUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceBackupUpdateRequest from a JSON string
device_backup_update_request_instance = DeviceBackupUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(DeviceBackupUpdateRequest.to_json())

# convert the object into a dict
device_backup_update_request_dict = device_backup_update_request_instance.to_dict()
# create an instance of DeviceBackupUpdateRequest from a dict
device_backup_update_request_from_dict = DeviceBackupUpdateRequest.from_dict(device_backup_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


