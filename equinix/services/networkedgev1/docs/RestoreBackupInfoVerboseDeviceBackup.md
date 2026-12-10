# RestoreBackupInfoVerboseDeviceBackup

An object that has the device backup details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_backup** | [**DeviceBackupRestore**](DeviceBackupRestore.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.restore_backup_info_verbose_device_backup import RestoreBackupInfoVerboseDeviceBackup

# TODO update the JSON string below
json = "{}"
# create an instance of RestoreBackupInfoVerboseDeviceBackup from a JSON string
restore_backup_info_verbose_device_backup_instance = RestoreBackupInfoVerboseDeviceBackup.from_json(json)
# print the JSON string representation of the object
print(RestoreBackupInfoVerboseDeviceBackup.to_json())

# convert the object into a dict
restore_backup_info_verbose_device_backup_dict = restore_backup_info_verbose_device_backup_instance.to_dict()
# create an instance of RestoreBackupInfoVerboseDeviceBackup from a dict
restore_backup_info_verbose_device_backup_from_dict = RestoreBackupInfoVerboseDeviceBackup.from_dict(restore_backup_info_verbose_device_backup_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


