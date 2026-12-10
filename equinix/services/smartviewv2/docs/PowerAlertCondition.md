# PowerAlertCondition

Defines the condition that triggers a power alert

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**condition_type** | **str** | The type of condition that triggers the alert (e.g., EXCEEDS, FALLS_BELOW) | [optional] 
**event_type** | **str** | The power metric being monitored (e.g., CAGE_DRAW, CABINET_DRAW_TO_USABLE_KVA) | [optional] 
**threshold** | [**PowerAlertThreshold**](PowerAlertThreshold.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_alert_condition import PowerAlertCondition

# TODO update the JSON string below
json = "{}"
# create an instance of PowerAlertCondition from a JSON string
power_alert_condition_instance = PowerAlertCondition.from_json(json)
# print the JSON string representation of the object
print(PowerAlertCondition.to_json())

# convert the object into a dict
power_alert_condition_dict = power_alert_condition_instance.to_dict()
# create an instance of PowerAlertCondition from a dict
power_alert_condition_from_dict = PowerAlertCondition.from_dict(power_alert_condition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


