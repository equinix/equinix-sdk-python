# DeviceBackupRestore

Details of a device backup for restore

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | The unique ID of the backup. | [optional] 
**name** | **str** | The name of the backup. | [optional] 
**status** | [**DeviceBackupInfoVerboseStatus**](DeviceBackupInfoVerboseStatus.md) |  | [optional] 
**delete_allowed** | **bool** | Whether you can delete the backup. Only backups in the COMPELTED or FAILED states can be deleted. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_backup_restore import DeviceBackupRestore

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceBackupRestore from a JSON string
device_backup_restore_instance = DeviceBackupRestore.from_json(json)
# print the JSON string representation of the object
print(DeviceBackupRestore.to_json())

# convert the object into a dict
device_backup_restore_dict = device_backup_restore_instance.to_dict()
# create an instance of DeviceBackupRestore from a dict
device_backup_restore_from_dict = DeviceBackupRestore.from_dict(device_backup_restore_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


