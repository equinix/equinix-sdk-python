# TrendingEnvironmentDataPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | ibx code | [optional] 
**account_no** | **str** | customer account num | [optional] 
**interval** | **str** | interval | [optional] 
**datapoint** | **str** | data point for which the timeseries data is fetched | [optional] 
**uom** | **str** | unit of measure used for the datapoint | [optional] 
**series** | [**List[DataValue]**](DataValue.md) | Time series data for the data point | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.trending_environment_data_pay_load import TrendingEnvironmentDataPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of TrendingEnvironmentDataPayLoad from a JSON string
trending_environment_data_pay_load_instance = TrendingEnvironmentDataPayLoad.from_json(json)
# print the JSON string representation of the object
print(TrendingEnvironmentDataPayLoad.to_json())

# convert the object into a dict
trending_environment_data_pay_load_dict = trending_environment_data_pay_load_instance.to_dict()
# create an instance of TrendingEnvironmentDataPayLoad from a dict
trending_environment_data_pay_load_from_dict = TrendingEnvironmentDataPayLoad.from_dict(trending_environment_data_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


