# PolledThroughputMetrics


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interval_date_time** | **datetime** | The end of a polled time period. | [optional] 
**mean** | **float** | Mean traffic throughput. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.polled_throughput_metrics import PolledThroughputMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of PolledThroughputMetrics from a JSON string
polled_throughput_metrics_instance = PolledThroughputMetrics.from_json(json)
# print the JSON string representation of the object
print(PolledThroughputMetrics.to_json())

# convert the object into a dict
polled_throughput_metrics_dict = polled_throughput_metrics_instance.to_dict()
# create an instance of PolledThroughputMetrics from a dict
polled_throughput_metrics_from_dict = PolledThroughputMetrics.from_dict(polled_throughput_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


