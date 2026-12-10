# TrendingPowerDataPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** |  | [optional] 
**ibx** | **str** |  | [optional] 
**level_type** | [**TrendingPowerDataPayLoadLevelType**](TrendingPowerDataPayLoadLevelType.md) |  | [optional] 
**level_value** | **str** | ibx code, cage unique space id, cabinet unique space id and serial number for levelType ibx, cage, cabinet, circuit resp. | [optional] 
**interval** | [**TrendingPowerDataPayLoadInterval**](TrendingPowerDataPayLoadInterval.md) |  | [optional] 
**data** | [**List[ComparisonDataTrend]**](ComparisonDataTrend.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.trending_power_data_pay_load import TrendingPowerDataPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of TrendingPowerDataPayLoad from a JSON string
trending_power_data_pay_load_instance = TrendingPowerDataPayLoad.from_json(json)
# print the JSON string representation of the object
print(TrendingPowerDataPayLoad.to_json())

# convert the object into a dict
trending_power_data_pay_load_dict = trending_power_data_pay_load_instance.to_dict()
# create an instance of TrendingPowerDataPayLoad from a dict
trending_power_data_pay_load_from_dict = TrendingPowerDataPayLoad.from_dict(trending_power_data_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


