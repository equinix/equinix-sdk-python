# AlertThresholdDetails

threshold details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **str** | threshold unit | [optional] 
**max_value** | **str** | threshold max value | [optional] 
**min_value** | **str** | threshold min value | [optional] 
**value** | **str** | threshold value | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_threshold_details import AlertThresholdDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlertThresholdDetails from a JSON string
alert_threshold_details_instance = AlertThresholdDetails.from_json(json)
# print the JSON string representation of the object
print(AlertThresholdDetails.to_json())

# convert the object into a dict
alert_threshold_details_dict = alert_threshold_details_instance.to_dict()
# create an instance of AlertThresholdDetails from a dict
alert_threshold_details_from_dict = AlertThresholdDetails.from_dict(alert_threshold_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


