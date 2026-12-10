# PowerCabinetRatingValueWithUnit

cabinetRating details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | CabinetRating reading value | 
**unit** | **str** | CabinetRating reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.power_cabinet_rating_value_with_unit import PowerCabinetRatingValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of PowerCabinetRatingValueWithUnit from a JSON string
power_cabinet_rating_value_with_unit_instance = PowerCabinetRatingValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(PowerCabinetRatingValueWithUnit.to_json())

# convert the object into a dict
power_cabinet_rating_value_with_unit_dict = power_cabinet_rating_value_with_unit_instance.to_dict()
# create an instance of PowerCabinetRatingValueWithUnit from a dict
power_cabinet_rating_value_with_unit_from_dict = PowerCabinetRatingValueWithUnit.from_dict(power_cabinet_rating_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


