# TrendingPowerData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**TrendingPowerDataPayLoad**](TrendingPowerDataPayLoad.md) |  | [optional] 
**status** | [**TrendingPowerDataStatus**](TrendingPowerDataStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.trending_power_data import TrendingPowerData

# TODO update the JSON string below
json = "{}"
# create an instance of TrendingPowerData from a JSON string
trending_power_data_instance = TrendingPowerData.from_json(json)
# print the JSON string representation of the object
print(TrendingPowerData.to_json())

# convert the object into a dict
trending_power_data_dict = trending_power_data_instance.to_dict()
# create an instance of TrendingPowerData from a dict
trending_power_data_from_dict = TrendingPowerData.from_dict(trending_power_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


