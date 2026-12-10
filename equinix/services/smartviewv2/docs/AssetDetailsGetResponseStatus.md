# AssetDetailsGetResponseStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**EnvironmentDataResponseStatusType**](EnvironmentDataResponseStatusType.md) |  | [optional] 
**statuscode** | **float** | [1000|3001|3002|3003|4000] are the possible status codes | [optional] 
**msg** | **str** | [Ok|Permission Denied|Invalid Account number|Invalid IBX|Invalid LevelType|Invalid LevelValue|Invalid Interval|Invalid From/To Date|INVALID_SESSION|INVALID_SESSION_IBX|INTERNAL_ERROR] are the possible messages | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_details_get_response_status import AssetDetailsGetResponseStatus

# TODO update the JSON string below
json = "{}"
# create an instance of AssetDetailsGetResponseStatus from a JSON string
asset_details_get_response_status_instance = AssetDetailsGetResponseStatus.from_json(json)
# print the JSON string representation of the object
print(AssetDetailsGetResponseStatus.to_json())

# convert the object into a dict
asset_details_get_response_status_dict = asset_details_get_response_status_instance.to_dict()
# create an instance of AssetDetailsGetResponseStatus from a dict
asset_details_get_response_status_from_dict = AssetDetailsGetResponseStatus.from_dict(asset_details_get_response_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


