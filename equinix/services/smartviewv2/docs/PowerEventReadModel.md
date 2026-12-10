# PowerEventReadModel

Represents a single power event

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Database ID of the power event | [optional] 
**alert_uid** | **str** | Unique identifier of the power event | [optional] 
**trace_uid** | **str** | Trace unique ID related to the power event status change | [optional] 
**status** | [**PowerEventReadModelStatus**](PowerEventReadModelStatus.md) |  | [optional] 
**asset** | [**PowerEventAssetReadModel**](PowerEventAssetReadModel.md) |  | [optional] 
**active_processing** | [**PowerEventProcessingTimeReadModel**](PowerEventProcessingTimeReadModel.md) |  | [optional] 
**category** | **str** | Category of the power event | [optional] 
**event_type** | **str** | Type of power event (e.g., CAGE_DRAW, CABINET_DRAW_TO_USABLE_KVA) | [optional] 
**condition_type** | **str** | Condition type that triggered the event (e.g., EXCEEDS, FALLS_BELOW) | [optional] 
**trigger_value** | **str** | The threshold value that was configured to trigger the event | [optional] 
**current_value** | **str** | The actual value at the time the event was triggered | [optional] 
**account_no** | **str** | Customer account number associated with the event | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_event_read_model import PowerEventReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of PowerEventReadModel from a JSON string
power_event_read_model_instance = PowerEventReadModel.from_json(json)
# print the JSON string representation of the object
print(PowerEventReadModel.to_json())

# convert the object into a dict
power_event_read_model_dict = power_event_read_model_instance.to_dict()
# create an instance of PowerEventReadModel from a dict
power_event_read_model_from_dict = PowerEventReadModel.from_dict(power_event_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


