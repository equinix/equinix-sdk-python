# GetDeviceBackupsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[DeviceBackupInfoVerbose]**](DeviceBackupInfoVerbose.md) | Array of available backups | 

## Example

```python
from equinix.services.networkedgev1.models.get_device_backups_response import GetDeviceBackupsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetDeviceBackupsResponse from a JSON string
get_device_backups_response_instance = GetDeviceBackupsResponse.from_json(json)
# print the JSON string representation of the object
print(GetDeviceBackupsResponse.to_json())

# convert the object into a dict
get_device_backups_response_dict = get_device_backups_response_instance.to_dict()
# create an instance of GetDeviceBackupsResponse from a dict
get_device_backups_response_from_dict = GetDeviceBackupsResponse.from_dict(get_device_backups_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


