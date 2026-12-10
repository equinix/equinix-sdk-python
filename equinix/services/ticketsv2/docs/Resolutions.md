# Resolutions

Resolution events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identifier of an activity. | [optional] 
**type** | **str** | type of event. | [optional] 
**status** | **str** |  | [optional] 
**description** | **str** | type of description. | [optional] 
**price** | **str** | charges. | [optional] 
**hours** | **str** | hours | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.resolutions import Resolutions

# TODO update the JSON string below
json = "{}"
# create an instance of Resolutions from a JSON string
resolutions_instance = Resolutions.from_json(json)
# print the JSON string representation of the object
print(Resolutions.to_json())

# convert the object into a dict
resolutions_dict = resolutions_instance.to_dict()
# create an instance of Resolutions from a dict
resolutions_from_dict = Resolutions.from_dict(resolutions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


