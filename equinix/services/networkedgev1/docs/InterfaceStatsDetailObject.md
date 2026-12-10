# InterfaceStatsDetailObject

Detailed interface statistics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date_time** | **datetime** | Start time of the duration for which you want stats. | [optional] 
**end_date_time** | **datetime** | End time of the duration for which you want stats. | [optional] 
**unit** | **str** | Unit. | [optional] 
**inbound** | [**InterfaceStatsofTraffic**](InterfaceStatsofTraffic.md) |  | [optional] 
**outbound** | [**InterfaceStatsofTraffic**](InterfaceStatsofTraffic.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.interface_stats_detail_object import InterfaceStatsDetailObject

# TODO update the JSON string below
json = "{}"
# create an instance of InterfaceStatsDetailObject from a JSON string
interface_stats_detail_object_instance = InterfaceStatsDetailObject.from_json(json)
# print the JSON string representation of the object
print(InterfaceStatsDetailObject.to_json())

# convert the object into a dict
interface_stats_detail_object_dict = interface_stats_detail_object_instance.to_dict()
# create an instance of InterfaceStatsDetailObject from a dict
interface_stats_detail_object_from_dict = InterfaceStatsDetailObject.from_dict(interface_stats_detail_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


