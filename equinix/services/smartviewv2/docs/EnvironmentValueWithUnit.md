# EnvironmentValueWithUnit

reading details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | Environmental reading value | 
**unit** | **str** | Environmental reading unit | 

## Example

```python
from equinix.services.smartviewv2.models.environment_value_with_unit import EnvironmentValueWithUnit

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentValueWithUnit from a JSON string
environment_value_with_unit_instance = EnvironmentValueWithUnit.from_json(json)
# print the JSON string representation of the object
print(EnvironmentValueWithUnit.to_json())

# convert the object into a dict
environment_value_with_unit_dict = environment_value_with_unit_instance.to_dict()
# create an instance of EnvironmentValueWithUnit from a dict
environment_value_with_unit_from_dict = EnvironmentValueWithUnit.from_dict(environment_value_with_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


