# ConfigurationReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**threshold_value** | **str** | threshold value | [optional] 
**threshold_value_display_name** | **str** | threshold display value | [optional] 
**unit_of_measurement** | **str** | unit of measurement | [optional] 
**threshold_type** | [**ConfigurationReadModelThresholdType**](ConfigurationReadModelThresholdType.md) |  | [optional] 
**condition_name** | [**ConfigurationReadModelConditionName**](ConfigurationReadModelConditionName.md) |  | [optional] 
**customer_visible** | **bool** | asset is customer visible | [optional] 
**configuration_version** | **str** | alert configuration version | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.configuration_read_model import ConfigurationReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ConfigurationReadModel from a JSON string
configuration_read_model_instance = ConfigurationReadModel.from_json(json)
# print the JSON string representation of the object
print(ConfigurationReadModel.to_json())

# convert the object into a dict
configuration_read_model_dict = configuration_read_model_instance.to_dict()
# create an instance of ConfigurationReadModel from a dict
configuration_read_model_from_dict = ConfigurationReadModel.from_dict(configuration_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


