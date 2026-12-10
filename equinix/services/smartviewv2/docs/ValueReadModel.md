# ValueReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alert_tag_value** | **str** | tag reading raw value | [optional] 
**alert_tag_value_display_name** | **str** | tag reading display value | [optional] 
**active_alert_tag_value_display_name** | **str** | active tag reading display value | [optional] 
**current_tag_value** | **str** | current tag reading display value | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.value_read_model import ValueReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ValueReadModel from a JSON string
value_read_model_instance = ValueReadModel.from_json(json)
# print the JSON string representation of the object
print(ValueReadModel.to_json())

# convert the object into a dict
value_read_model_dict = value_read_model_instance.to_dict()
# create an instance of ValueReadModel from a dict
value_read_model_from_dict = ValueReadModel.from_dict(value_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


