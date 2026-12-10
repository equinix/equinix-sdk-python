# Environmental

Environmental messages provide the latest temperature and humidity readings at the IBX and zone levels.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** |  | 
**ibx** | **List[str]** |  | 
**level** | [**List[EnvironmentalLevelInner]**](EnvironmentalLevelInner.md) | This field is not required. If not provided in the request, subscription will include all environmental messages at the IBX, zone, and cage levels. If granularity is specified, at least one level must be provided. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.environmental import Environmental

# TODO update the JSON string below
json = "{}"
# create an instance of Environmental from a JSON string
environmental_instance = Environmental.from_json(json)
# print the JSON string representation of the object
print(Environmental.to_json())

# convert the object into a dict
environmental_dict = environmental_instance.to_dict()
# create an instance of Environmental from a dict
environmental_from_dict = Environmental.from_dict(environmental_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


