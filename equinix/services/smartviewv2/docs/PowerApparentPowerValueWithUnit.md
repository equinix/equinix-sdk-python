# PowerApparentPowerValueWithUnit

apparentPower details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | ApparentPower reading value | 
**unit** | **str** | ApparentPower reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_apparent_power_value_with_unit import PowerApparentPowerValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerApparentPowerValueWithUnit from a JSON string
power_apparent_power_value_with_unit_instance = PowerApparentPowerValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerApparentPowerValueWithUnit.to_json())

# convert the object into a dict
power_apparent_power_value_with_unit_dict = power_apparent_power_value_with_unit_instance.to_dict()
# create an instance of PowerApparentPowerValueWithUnit from a dict
power_apparent_power_value_with_unit_from_dict = PowerApparentPowerValueWithUnit.from_dict(power_apparent_power_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


