# ComparisonDataTrend

date and corresponding values

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**datetime** | **datetime** |  | [optional] 
**value** | **str** | trending values | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.comparison_data_trend import ComparisonDataTrend

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonDataTrend from a JSON string
comparison_data_trend_instance = ComparisonDataTrend.from_json(json)
# print the JSON string representation of the object
print(ComparisonDataTrend.to_json())

# convert the object into a dict
comparison_data_trend_dict = comparison_data_trend_instance.to_dict()
# create an instance of ComparisonDataTrend from a dict
comparison_data_trend_from_dict = ComparisonDataTrend.from_dict(comparison_data_trend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


