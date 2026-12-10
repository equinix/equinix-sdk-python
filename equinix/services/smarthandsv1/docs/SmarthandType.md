# SmarthandType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**SmarthandTypeType**](SmarthandTypeType.md) |  | 
**type_description** | **str** | Description of Smarthand Type | 

## Example

```python
from equinix.services.smarthandsv1.models.smarthand_type import SmarthandType

# TODO update the JSON string below
json = "{}"
# create an instance of SmarthandType from a JSON string
smarthand_type_instance = SmarthandType.from_json(json)
# print the JSON string representation of the object
print(SmarthandType.to_json())

# convert the object into a dict
smarthand_type_dict = smarthand_type_instance.to_dict()
# create an instance of SmarthandType from a dict
smarthand_type_from_dict = SmarthandType.from_dict(smarthand_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


