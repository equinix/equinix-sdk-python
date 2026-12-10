# PowerEventProcessingTimeReadModel

Processing time information for a power event

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**edge_collected_on** | **datetime** | Timestamp when the power event data was collected at the edge | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_event_processing_time_read_model import PowerEventProcessingTimeReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of PowerEventProcessingTimeReadModel from a JSON string
power_event_processing_time_read_model_instance = PowerEventProcessingTimeReadModel.from_json(json)
# print the JSON string representation of the object
print(PowerEventProcessingTimeReadModel.to_json())

# convert the object into a dict
power_event_processing_time_read_model_dict = power_event_processing_time_read_model_instance.to_dict()
# create an instance of PowerEventProcessingTimeReadModel from a dict
power_event_processing_time_read_model_from_dict = PowerEventProcessingTimeReadModel.from_dict(power_event_processing_time_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


