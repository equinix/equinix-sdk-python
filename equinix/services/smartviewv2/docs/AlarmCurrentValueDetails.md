# AlarmCurrentValueDetails

currentValue details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **str** | current value unit | [optional] 
**value** | **str** | current value value | [optional] 
**type** | **str** | current value type | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alarm_current_value_details import AlarmCurrentValueDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlarmCurrentValueDetails from a JSON string
alarm_current_value_details_instance = AlarmCurrentValueDetails.from_json(json)
# print the JSON string representation of the object
print(AlarmCurrentValueDetails.to_json())

# convert the object into a dict
alarm_current_value_details_dict = alarm_current_value_details_instance.to_dict()
# create an instance of AlarmCurrentValueDetails from a dict
alarm_current_value_details_from_dict = AlarmCurrentValueDetails.from_dict(alarm_current_value_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


