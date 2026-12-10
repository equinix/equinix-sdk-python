# PowerPowerFactorValueWithUnit

powerFactor details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | PowerFactor reading value | 
**unit** | **str** | PowerFactor reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_power_factor_value_with_unit import PowerPowerFactorValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerPowerFactorValueWithUnit from a JSON string
power_power_factor_value_with_unit_instance = PowerPowerFactorValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerPowerFactorValueWithUnit.to_json())

# convert the object into a dict
power_power_factor_value_with_unit_dict = power_power_factor_value_with_unit_instance.to_dict()
# create an instance of PowerPowerFactorValueWithUnit from a dict
power_power_factor_value_with_unit_from_dict = PowerPowerFactorValueWithUnit.from_dict(power_power_factor_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


