# GetDeviceUpgradeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[DeviceUpgradeDetailsResponse]**](DeviceUpgradeDetailsResponse.md) | Array of available upgrade history | 

## Example

```python
from equinix.services.networkedgev1.models.get_device_upgrade_response import GetDeviceUpgradeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetDeviceUpgradeResponse from a JSON string
get_device_upgrade_response_instance = GetDeviceUpgradeResponse.from_json(json)
# print the JSON string representation of the object
print(GetDeviceUpgradeResponse.to_json())

# convert the object into a dict
get_device_upgrade_response_dict = get_device_upgrade_response_instance.to_dict()
# create an instance of GetDeviceUpgradeResponse from a dict
get_device_upgrade_response_from_dict = GetDeviceUpgradeResponse.from_dict(get_device_upgrade_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


