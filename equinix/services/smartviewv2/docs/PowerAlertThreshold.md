# PowerAlertThreshold

Threshold configuration for a power alert condition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **str** | Unit of measurement for the threshold value (e.g., %) | [optional] 
**value** | **str** | Threshold value that triggers the alert | [optional] 
**min** | **object** | Minimum threshold value (used for range-based conditions) | [optional] 
**max** | **object** | Maximum threshold value (used for range-based conditions) | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_alert_threshold import PowerAlertThreshold

# TODO update the JSON string below
json = "{}"
# create an instance of PowerAlertThreshold from a JSON string
power_alert_threshold_instance = PowerAlertThreshold.from_json(json)
# print the JSON string representation of the object
print(PowerAlertThreshold.to_json())

# convert the object into a dict
power_alert_threshold_dict = power_alert_threshold_instance.to_dict()
# create an instance of PowerAlertThreshold from a dict
power_alert_threshold_from_dict = PowerAlertThreshold.from_dict(power_alert_threshold_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


