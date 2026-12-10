# RestoreBackupInfoVerboseServices

An object that has the analysis of services associated with the backup or services added to the device since the backup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_name** | [**ServiceInfo**](ServiceInfo.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.restore_backup_info_verbose_services import RestoreBackupInfoVerboseServices

# TODO update the JSON string below
json = "{}"
# create an instance of RestoreBackupInfoVerboseServices from a JSON string
restore_backup_info_verbose_services_instance = RestoreBackupInfoVerboseServices.from_json(json)
# print the JSON string representation of the object
print(RestoreBackupInfoVerboseServices.to_json())

# convert the object into a dict
restore_backup_info_verbose_services_dict = restore_backup_info_verbose_services_instance.to_dict()
# create an instance of RestoreBackupInfoVerboseServices from a dict
restore_backup_info_verbose_services_from_dict = RestoreBackupInfoVerboseServices.from_dict(restore_backup_info_verbose_services_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


