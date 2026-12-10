# Alarm

message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stream_id** | **str** | unique message id | 
**ibx** | **str** | ibx | 
**region** | **str** | region | [optional] 
**metro** | **str** | metro | [optional] 
**country** | **str** | country | [optional] 
**condition_name** | **str** | condition name | [optional] 
**severity** | **int** | severity | [optional] 
**type** | **str** | type | [optional] 
**heartbeat** | **bool** | heartbeat | [optional] 
**trigger_rule** | **str** | trigger rule | [optional] 
**definition_id** | **str** | unique message id | 
**current_value** | [**AlarmCurrentValueDetails**](AlarmCurrentValueDetails.md) |  | 
**asset** | [**AlarmAssetDetails**](AlarmAssetDetails.md) |  | 
**tag** | [**AlarmTagDetails**](AlarmTagDetails.md) |  | 
**status** | [**AlarmStatusDetails**](AlarmStatusDetails.md) |  | 
**threshold** | [**AlarmThresholdDetails**](AlarmThresholdDetails.md) |  | 
**triggered_time** | **str** | alarm triggered time | [optional] 
**processed_time** | **str** | alarm processed time | [optional] 
**normal_processed_time** | **str** | alarm normal processed time | [optional] 
**normal_triggered_time** | **str** | alarm normal triggered time | [optional] 
**data_quality** | **str** | data quality - Good | Bad | Uncertain | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alarm import Alarm

# TODO update the JSON string below
json = "{}"
# create an instance of Alarm from a JSON string
alarm_instance = Alarm.from_json(json)
# print the JSON string representation of the object
print(Alarm.to_json())

# convert the object into a dict
alarm_dict = alarm_instance.to_dict()
# create an instance of Alarm from a dict
alarm_from_dict = Alarm.from_dict(alarm_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


