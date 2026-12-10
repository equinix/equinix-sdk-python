# PowerCurrentValueWithUnit

current details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | Current reading value | 
**unit** | **str** | Current reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_current_value_with_unit import PowerCurrentValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerCurrentValueWithUnit from a JSON string
power_current_value_with_unit_instance = PowerCurrentValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerCurrentValueWithUnit.to_json())

# convert the object into a dict
power_current_value_with_unit_dict = power_current_value_with_unit_instance.to_dict()
# create an instance of PowerCurrentValueWithUnit from a dict
power_current_value_with_unit_from_dict = PowerCurrentValueWithUnit.from_dict(power_current_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


