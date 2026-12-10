# ServiceDetailSchedule

A work visit ticket is active for up to two weeks. For durations longer than two weeks, request security access order

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date_time** | **datetime** | Start Date Time (ISO Date)&lt;br&gt; Cannot Past Date. | 
**end_date_time** | **datetime** | End Date Time (ISO Date)&lt;br&gt;Cannot Past Date. | 

## Example

```python
from equinix.services.workvisitv1.models.service_detail_schedule import ServiceDetailSchedule

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceDetailSchedule from a JSON string
service_detail_schedule_instance = ServiceDetailSchedule.from_json(json)
# print the JSON string representation of the object
print(ServiceDetailSchedule.to_json())

# convert the object into a dict
service_detail_schedule_dict = service_detail_schedule_instance.to_dict()
# create an instance of ServiceDetailSchedule from a dict
service_detail_schedule_from_dict = ServiceDetailSchedule.from_dict(service_detail_schedule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


