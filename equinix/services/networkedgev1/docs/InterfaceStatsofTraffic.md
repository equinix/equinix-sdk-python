# InterfaceStatsofTraffic

Interface traffic statistics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max** | **float** | Max throughput during the time interval. | [optional] 
**mean** | **float** | Mean throughput during the time interval. | [optional] 
**last_polled** | **float** | The throughput of the last polled data. | [optional] 
**metrics** | [**List[PolledThroughputMetrics]**](PolledThroughputMetrics.md) | Array of polled throughput metrics | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.interface_statsof_traffic import InterfaceStatsofTraffic

# TODO update the JSON string below
json = "{}"
# create an instance of InterfaceStatsofTraffic from a JSON string
interface_statsof_traffic_instance = InterfaceStatsofTraffic.from_json(json)
# print the JSON string representation of the object
print(InterfaceStatsofTraffic.to_json())

# convert the object into a dict
interface_statsof_traffic_dict = interface_statsof_traffic_instance.to_dict()
# create an instance of InterfaceStatsofTraffic from a dict
interface_statsof_traffic_from_dict = InterfaceStatsofTraffic.from_dict(interface_statsof_traffic_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


