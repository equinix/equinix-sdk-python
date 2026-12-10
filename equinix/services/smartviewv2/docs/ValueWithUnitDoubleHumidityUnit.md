# ValueWithUnitDoubleHumidityUnit

Single value with related unit (e.g. percentage for humidity or Celsius degree for temperature).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** | Specific value, to be read together with unit. | 
**unit** | [**ValueWithUnitDoubleHumidityUnitUnit**](ValueWithUnitDoubleHumidityUnitUnit.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.value_with_unit_double_humidity_unit import ValueWithUnitDoubleHumidityUnit

# TODO update the JSON string below
json = "{}"
# create an instance of ValueWithUnitDoubleHumidityUnit from a JSON string
value_with_unit_double_humidity_unit_instance = ValueWithUnitDoubleHumidityUnit.from_json(json)
# print the JSON string representation of the object
print(ValueWithUnitDoubleHumidityUnit.to_json())

# convert the object into a dict
value_with_unit_double_humidity_unit_dict = value_with_unit_double_humidity_unit_instance.to_dict()
# create an instance of ValueWithUnitDoubleHumidityUnit from a dict
value_with_unit_double_humidity_unit_from_dict = ValueWithUnitDoubleHumidityUnit.from_dict(value_with_unit_double_humidity_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


