# DataValue

This object contains a single reading for the data point.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | reading value for the datapoint | [optional] 
**modifiers** | **List[str]** | modifiers applicable for the reading value | [optional] 
**datetime** | **datetime** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.data_value import DataValue

# TODO update the JSON string below
json = "{}"
# create an instance of DataValue from a JSON string
data_value_instance = DataValue.from_json(json)
# print the JSON string representation of the object
print(DataValue.to_json())

# convert the object into a dict
data_value_dict = data_value_instance.to_dict()
# create an instance of DataValue from a dict
data_value_from_dict = DataValue.from_dict(data_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


