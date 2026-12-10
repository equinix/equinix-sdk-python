# WorkvisitsAdditionalInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**visit_start_date_time** | **datetime** | Requested start date and time of the work visit in UTC timezone in ISO 8601 format | [optional] 
**visit_end_date_time** | **datetime** | Requested end date and time of the work visit in UTC timezone in ISO 8601 format | [optional] 
**open_cabinet** | **bool** | This is an additional request for Equinix to open your secure cabinet during the work visit.  When &#x60;true&#x60;, Equinix staff will open cabinet during work visit. | [optional] [default to False]

## Example

```python
from equinix.services.workvisitsv2.models.workvisits_additional_info import WorkvisitsAdditionalInfo

# TODO update the JSON string below
json = "{}"
# create an instance of WorkvisitsAdditionalInfo from a JSON string
workvisits_additional_info_instance = WorkvisitsAdditionalInfo.from_json(json)
# print the JSON string representation of the object
print(WorkvisitsAdditionalInfo.to_json())

# convert the object into a dict
workvisits_additional_info_dict = workvisits_additional_info_instance.to_dict()
# create an instance of WorkvisitsAdditionalInfo from a dict
workvisits_additional_info_from_dict = WorkvisitsAdditionalInfo.from_dict(workvisits_additional_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


