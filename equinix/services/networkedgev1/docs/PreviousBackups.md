# PreviousBackups


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | The unique Id of a backup. | [optional] 
**status** | [**DeviceBackupInfoVerboseStatus**](DeviceBackupInfoVerboseStatus.md) |  | [optional] 
**created_by** | **str** | Created by. | [optional] 
**created_date_time** | **datetime** | Created date. | [optional] 
**last_updated_date_time** | **datetime** | Last updated date. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.previous_backups import PreviousBackups

# TODO update the JSON string below
json = "{}"
# create an instance of PreviousBackups from a JSON string
previous_backups_instance = PreviousBackups.from_json(json)
# print the JSON string representation of the object
print(PreviousBackups.to_json())

# convert the object into a dict
previous_backups_dict = previous_backups_instance.to_dict()
# create an instance of PreviousBackups from a dict
previous_backups_from_dict = PreviousBackups.from_dict(previous_backups_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


