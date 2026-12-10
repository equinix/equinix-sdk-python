# RestoreBackupInfoVerbose


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_backup** | [**RestoreBackupInfoVerboseDeviceBackup**](RestoreBackupInfoVerboseDeviceBackup.md) |  | [optional] 
**services** | [**RestoreBackupInfoVerboseServices**](RestoreBackupInfoVerboseServices.md) |  | [optional] 
**restore_allowed_after_delete_or_edit** | **bool** | If True, the backup is restorable once you perform the recommended opertions. If False, the backup is not restorable. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.restore_backup_info_verbose import RestoreBackupInfoVerbose

# TODO update the JSON string below
json = "{}"
# create an instance of RestoreBackupInfoVerbose from a JSON string
restore_backup_info_verbose_instance = RestoreBackupInfoVerbose.from_json(json)
# print the JSON string representation of the object
print(RestoreBackupInfoVerbose.to_json())

# convert the object into a dict
restore_backup_info_verbose_dict = restore_backup_info_verbose_instance.to_dict()
# create an instance of RestoreBackupInfoVerbose from a dict
restore_backup_info_verbose_from_dict = RestoreBackupInfoVerbose.from_dict(restore_backup_info_verbose_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


