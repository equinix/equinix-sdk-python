# ScheduleInfo

Use this model to pass the scheduling option that best meets your needs. Please remember that additional approvals or fees may be required for expedited requests.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule_type** | [**ScheduleInfoScheduleType**](ScheduleInfoScheduleType.md) |  | 
**requested_start_date** | **datetime** | Requested Start Date Time (ISO Date)&lt;br&gt; Cannot Past Date. | [optional] 
**requested_completion_date** | **datetime** | Requested Completion Date Time (ISO Date)&lt;br&gt;Cannot Past Date. | [optional] 

## Example

```python
from equinix.services.smarthandsv1.models.schedule_info import ScheduleInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ScheduleInfo from a JSON string
schedule_info_instance = ScheduleInfo.from_json(json)
# print the JSON string representation of the object
print(ScheduleInfo.to_json())

# convert the object into a dict
schedule_info_dict = schedule_info_instance.to_dict()
# create an instance of ScheduleInfo from a dict
schedule_info_from_dict = ScheduleInfo.from_dict(schedule_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


