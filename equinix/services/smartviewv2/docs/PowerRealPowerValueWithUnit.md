# PowerRealPowerValueWithUnit

realPower details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | RealPower reading value | 
**unit** | **str** | RealPower reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_real_power_value_with_unit import PowerRealPowerValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerRealPowerValueWithUnit from a JSON string
power_real_power_value_with_unit_instance = PowerRealPowerValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerRealPowerValueWithUnit.to_json())

# convert the object into a dict
power_real_power_value_with_unit_dict = power_real_power_value_with_unit_instance.to_dict()
# create an instance of PowerRealPowerValueWithUnit from a dict
power_real_power_value_with_unit_from_dict = PowerRealPowerValueWithUnit.from_dict(power_real_power_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


