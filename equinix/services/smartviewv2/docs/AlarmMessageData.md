# AlarmMessageData

alarm message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | message type | [default to 'system-alert']
**data** | [**Alarm**](Alarm.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.alarm_message_data import AlarmMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of AlarmMessageData from a JSON string
alarm_message_data_instance = AlarmMessageData.from_json(json)
# print the JSON string representation of the object
print(AlarmMessageData.to_json())

# convert the object into a dict
alarm_message_data_dict = alarm_message_data_instance.to_dict()
# create an instance of AlarmMessageData from a dict
alarm_message_data_from_dict = AlarmMessageData.from_dict(alarm_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


