# ValueWithUnitDoubleTemperatureUnit

Single value with related unit (e.g. percentage for humidity or Celsius degree for temperature).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **float** | Specific value, to be read together with unit. | 
**unit** | [**ValueWithUnitDoubleTemperatureUnitUnit**](ValueWithUnitDoubleTemperatureUnitUnit.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.value_with_unit_double_temperature_unit import ValueWithUnitDoubleTemperatureUnit

# TODO update the JSON string below
json = "{}"
# create an instance of ValueWithUnitDoubleTemperatureUnit from a JSON string
value_with_unit_double_temperature_unit_instance = ValueWithUnitDoubleTemperatureUnit.from_json(json)
# print the JSON string representation of the object
print(ValueWithUnitDoubleTemperatureUnit.to_json())

# convert the object into a dict
value_with_unit_double_temperature_unit_dict = value_with_unit_double_temperature_unit_instance.to_dict()
# create an instance of ValueWithUnitDoubleTemperatureUnit from a dict
value_with_unit_double_temperature_unit_from_dict = ValueWithUnitDoubleTemperatureUnit.from_dict(value_with_unit_double_temperature_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


