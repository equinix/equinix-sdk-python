# AlarmTagDetails

tag details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | tag id | [optional] 
**display_name** | **str** | tag display name | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alarm_tag_details import AlarmTagDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlarmTagDetails from a JSON string
alarm_tag_details_instance = AlarmTagDetails.from_json(json)
# print the JSON string representation of the object
print(AlarmTagDetails.to_json())

# convert the object into a dict
alarm_tag_details_dict = alarm_tag_details_instance.to_dict()
# create an instance of AlarmTagDetails from a dict
alarm_tag_details_from_dict = AlarmTagDetails.from_dict(alarm_tag_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


