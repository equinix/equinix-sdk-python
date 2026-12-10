# PowerContractualPowerValueWithUnit

contractualPower details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | ContractualPower reading value | 
**unit** | **str** | ContractualPower reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_contractual_power_value_with_unit import PowerContractualPowerValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerContractualPowerValueWithUnit from a JSON string
power_contractual_power_value_with_unit_instance = PowerContractualPowerValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerContractualPowerValueWithUnit.to_json())

# convert the object into a dict
power_contractual_power_value_with_unit_dict = power_contractual_power_value_with_unit_instance.to_dict()
# create an instance of PowerContractualPowerValueWithUnit from a dict
power_contractual_power_value_with_unit_from_dict = PowerContractualPowerValueWithUnit.from_dict(power_contractual_power_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


