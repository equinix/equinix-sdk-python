# MeteredPowerValueWithUnit

reading details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | reading value | 
**unit** | **str** | reading unit | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.metered_power_value_with_unit import MeteredPowerValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of MeteredPowerValueWithUnit from a JSON string
metered_power_value_with_unit_instance = MeteredPowerValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(MeteredPowerValueWithUnit.to_json())

# convert the object into a dict
metered_power_value_with_unit_dict = metered_power_value_with_unit_instance.to_dict()
# create an instance of MeteredPowerValueWithUnit from a dict
metered_power_value_with_unit_from_dict = MeteredPowerValueWithUnit.from_dict(metered_power_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


