# AssetsListStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**EnvironmentDataResponseStatusType**](EnvironmentDataResponseStatusType.md) |  | [optional] 
**statuscode** | **float** | [1000|3001|3002|3003|4000] are the possible status codes | [optional] 
**msg** | **str** | [Ok|Permission Denied|Invalid Account number|Invalid IBX|Invalid LevelType|Invalid LevelValue|Invalid Interval|Invalid From/To Date|INVALID_SESSION|INVALID_SESSION_IBX|INTERNAL_ERROR] are the possible messages possible messages | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.assets_list_status import AssetsListStatus

# TODO update the JSON string below
json = "{}"
# create an instance of AssetsListStatus from a JSON string
assets_list_status_instance = AssetsListStatus.from_json(json)
# print the JSON string representation of the object
print(AssetsListStatus.to_json())

# convert the object into a dict
assets_list_status_dict = assets_list_status_instance.to_dict()
# create an instance of AssetsListStatus from a dict
assets_list_status_from_dict = AssetsListStatus.from_dict(assets_list_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


