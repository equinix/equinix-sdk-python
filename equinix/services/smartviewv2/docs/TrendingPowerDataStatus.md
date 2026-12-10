# TrendingPowerDataStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**EnvironmentDataResponseStatusType**](EnvironmentDataResponseStatusType.md) |  | [optional] 
**statuscode** | **float** | [1000|3001|3002|3003|4000] are the possible status codes | [optional] 
**msg** | **str** | [Ok|Permission Denied|Invalid Account number|Invalid IBX|Invalid LevelType|Invalid LevelValue|Invalid Interval|Invalid From/To Date|From/ToDate interval is 7 days for recording and 1 year for 1d|INVALID_SESSION|INVALID_SESSION_IBX|INTERNAL_ERROR] are the possible messages | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.trending_power_data_status import TrendingPowerDataStatus

# TODO update the JSON string below
json = "{}"
# create an instance of TrendingPowerDataStatus from a JSON string
trending_power_data_status_instance = TrendingPowerDataStatus.from_json(json)
# print the JSON string representation of the object
print(TrendingPowerDataStatus.to_json())

# convert the object into a dict
trending_power_data_status_dict = trending_power_data_status_instance.to_dict()
# create an instance of TrendingPowerDataStatus from a dict
trending_power_data_status_from_dict = TrendingPowerDataStatus.from_dict(trending_power_data_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


