# TagPointValueWithUnit

reading details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | reading value | 
**unit** | **str** | reading unit | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.tag_point_value_with_unit import TagPointValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of TagPointValueWithUnit from a JSON string
tag_point_value_with_unit_instance = TagPointValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(TagPointValueWithUnit.to_json())

# convert the object into a dict
tag_point_value_with_unit_dict = tag_point_value_with_unit_instance.to_dict()
# create an instance of TagPointValueWithUnit from a dict
tag_point_value_with_unit_from_dict = TagPointValueWithUnit.from_dict(tag_point_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


