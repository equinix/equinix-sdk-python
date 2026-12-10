# ValueWithUnit

Single value with related unit (e.g. percentage for humidity or Celsius degree for temperature).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** | Specific value, to be read together with unit. | 
**unit** | **str** | Unit for value. | 

## Example

```python
from equinix.services.smartviewv2.models.value_with_unit import ValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of ValueWithUnit from a JSON string
value_with_unit_instance = ValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(ValueWithUnit.to_json())

# convert the object into a dict
value_with_unit_dict = value_with_unit_instance.to_dict()
# create an instance of ValueWithUnit from a dict
value_with_unit_from_dict = ValueWithUnit.from_dict(value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


