# EnvironmentDataPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | ibx code | [optional] 
**account_no** | **str** | account number | [optional] 
**zone** | **str** | zone unique space id | [optional] 
**cage** | **str** | cage unique space id | [optional] 
**cabinet** | **str** | cabinet unique space id | [optional] 
**sensor** | **str** | sensor id | [optional] 
**temperature** | **str** | current temperature | [optional] 
**humidity** | **str** | current humidity | [optional] 
**timestamp** | **str** | epoch timestamp when the current reading was read | [optional] 
**temperature_uom** | **str** | unit of measure for temperature values | [optional] 
**humidity_uom** | **str** | unit of measure for humidity | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environment_data_pay_load import EnvironmentDataPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentDataPayLoad from a JSON string
environment_data_pay_load_instance = EnvironmentDataPayLoad.from_json(json)
# print the JSON string representation of the object
print(EnvironmentDataPayLoad.to_json())

# convert the object into a dict
environment_data_pay_load_dict = environment_data_pay_load_instance.to_dict()
# create an instance of EnvironmentDataPayLoad from a dict
environment_data_pay_load_from_dict = EnvironmentDataPayLoad.from_dict(environment_data_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


