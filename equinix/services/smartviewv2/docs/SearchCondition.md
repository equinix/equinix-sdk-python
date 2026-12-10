# SearchCondition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_property** | **str** | Field name | 
**operator** | [**SearchConditionOperator**](SearchConditionOperator.md) |  | 
**values** | **List[str]** | Array of values to be compared with the field. | 

## Example

```python
from equinix.services.smartviewv2.models.search_condition import SearchCondition

# TODO update the JSON string below
json = "{}"
# create an instance of SearchCondition from a JSON string
search_condition_instance = SearchCondition.from_json(json)
# print the JSON string representation of the object
print(SearchCondition.to_json())

# convert the object into a dict
search_condition_dict = search_condition_instance.to_dict()
# create an instance of SearchCondition from a dict
search_condition_from_dict = SearchCondition.from_dict(search_condition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


