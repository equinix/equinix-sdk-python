# InterfaceStatsObject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stats** | [**InterfaceStatsDetailObject**](InterfaceStatsDetailObject.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.interface_stats_object import InterfaceStatsObject

# TODO update the JSON string below
json = "{}"
# create an instance of InterfaceStatsObject from a JSON string
interface_stats_object_instance = InterfaceStatsObject.from_json(json)
# print the JSON string representation of the object
print(InterfaceStatsObject.to_json())

# convert the object into a dict
interface_stats_object_dict = interface_stats_object_instance.to_dict()
# create an instance of InterfaceStatsObject from a dict
interface_stats_object_from_dict = InterfaceStatsObject.from_dict(interface_stats_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


