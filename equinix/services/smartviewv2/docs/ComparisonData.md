# ComparisonData

comparison of readings with the current reading for specified datapoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**datapoint** | [**ComparisonDataDatapoint**](ComparisonDataDatapoint.md) |  | [optional] 
**yesterday** | **float** | comparison for the current value of the datapoint with yesterday&#39;s value | [optional] 
**last_week** | **float** | comparison for the current value of the datapoint with last week&#39;s value | [optional] 
**last_month** | **float** | comparison for the current value of the datapoint with the last month&#39;s value | [optional] 
**last_quarter** | **float** | comparison for the current value of the datapoint with the last quarter&#39;s value | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.comparison_data import ComparisonData

# TODO update the JSON string below
json = "{}"
# create an instance of ComparisonData from a JSON string
comparison_data_instance = ComparisonData.from_json(json)
# print the JSON string representation of the object
print(ComparisonData.to_json())

# convert the object into a dict
comparison_data_dict = comparison_data_instance.to_dict()
# create an instance of ComparisonData from a dict
comparison_data_from_dict = ComparisonData.from_dict(comparison_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


