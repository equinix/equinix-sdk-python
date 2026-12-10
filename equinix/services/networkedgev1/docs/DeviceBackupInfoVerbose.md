# DeviceBackupInfoVerbose


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | The unique Id of the device backup. | [optional] 
**name** | **str** | The name of the backup. | [optional] 
**version** | **str** | Version of the device | [optional] 
**type** | [**DeviceBackupInfoVerboseType**](DeviceBackupInfoVerboseType.md) |  | [optional] 
**status** | [**DeviceBackupInfoVerboseStatus**](DeviceBackupInfoVerboseStatus.md) |  | [optional] 
**created_by** | **str** | Created by. | [optional] 
**last_updated_date_time** | **datetime** | Last updated date. | [optional] 
**download_url** | **str** | URL where you can download the backup. | [optional] 
**delete_allowed** | **bool** | Whether or not you can delete the backup. | [optional] 
**restores** | [**List[PreviousBackups]**](PreviousBackups.md) |  | [optional] 
**device_uuid** | **str** | Unique Id of the device | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.device_backup_info_verbose import DeviceBackupInfoVerbose

# TODO update the JSON string below
json = "{}"
# create an instance of DeviceBackupInfoVerbose from a JSON string
device_backup_info_verbose_instance = DeviceBackupInfoVerbose.from_json(json)
# print the JSON string representation of the object
print(DeviceBackupInfoVerbose.to_json())

# convert the object into a dict
device_backup_info_verbose_dict = device_backup_info_verbose_instance.to_dict()
# create an instance of DeviceBackupInfoVerbose from a dict
device_backup_info_verbose_from_dict = DeviceBackupInfoVerbose.from_dict(device_backup_info_verbose_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


