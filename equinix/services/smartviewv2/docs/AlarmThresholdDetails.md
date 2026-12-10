# AlarmThresholdDetails

threshold details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **str** | threshold unit | [optional] 
**state_limit** | **str** | threshold state limit | [optional] 
**message** | **str** | threshold message | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alarm_threshold_details import AlarmThresholdDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlarmThresholdDetails from a JSON string
alarm_threshold_details_instance = AlarmThresholdDetails.from_json(json)
# print the JSON string representation of the object
print(AlarmThresholdDetails.to_json())

# convert the object into a dict
alarm_threshold_details_dict = alarm_threshold_details_instance.to_dict()
# create an instance of AlarmThresholdDetails from a dict
alarm_threshold_details_from_dict = AlarmThresholdDetails.from_dict(alarm_threshold_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


