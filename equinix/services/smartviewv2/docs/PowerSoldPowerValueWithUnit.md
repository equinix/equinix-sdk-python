# PowerSoldPowerValueWithUnit

soldPower details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | SoldPower reading value | 
**unit** | **str** | SoldPower reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_sold_power_value_with_unit import PowerSoldPowerValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerSoldPowerValueWithUnit from a JSON string
power_sold_power_value_with_unit_instance = PowerSoldPowerValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerSoldPowerValueWithUnit.to_json())

# convert the object into a dict
power_sold_power_value_with_unit_dict = power_sold_power_value_with_unit_instance.to_dict()
# create an instance of PowerSoldPowerValueWithUnit from a dict
power_sold_power_value_with_unit_from_dict = PowerSoldPowerValueWithUnit.from_dict(power_sold_power_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


