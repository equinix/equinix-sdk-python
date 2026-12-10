# PowerSoldCurrentValueWithUnit

soldCurrent details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | SoldCurrent reading value | 
**unit** | **str** | SoldCurrent reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_sold_current_value_with_unit import PowerSoldCurrentValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerSoldCurrentValueWithUnit from a JSON string
power_sold_current_value_with_unit_instance = PowerSoldCurrentValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerSoldCurrentValueWithUnit.to_json())

# convert the object into a dict
power_sold_current_value_with_unit_dict = power_sold_current_value_with_unit_instance.to_dict()
# create an instance of PowerSoldCurrentValueWithUnit from a dict
power_sold_current_value_with_unit_from_dict = PowerSoldCurrentValueWithUnit.from_dict(power_sold_current_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


