# AlarmStatusDetails

status details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**acknowledged** | **bool** | status acknowledged | [optional] 
**acknowledgement_time** | **str** | status acknowledgement time | [optional] 
**cleared** | **bool** | status cleared | [optional] 
**active** | **bool** | status active | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alarm_status_details import AlarmStatusDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlarmStatusDetails from a JSON string
alarm_status_details_instance = AlarmStatusDetails.from_json(json)
# print the JSON string representation of the object
print(AlarmStatusDetails.to_json())

# convert the object into a dict
alarm_status_details_dict = alarm_status_details_instance.to_dict()
# create an instance of AlarmStatusDetails from a dict
alarm_status_details_from_dict = AlarmStatusDetails.from_dict(alarm_status_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


