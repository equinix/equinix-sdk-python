# PowerAlertContactMethod

A contact method (SMS or email) for alert notifications

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **str** | The contact value (phone number for SMS, email address for email) | [optional] 
**enabled** | **bool** | Whether this contact method is enabled for notifications | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_alert_contact_method import PowerAlertContactMethod

# TODO update the JSON string below
json = "{}"
# create an instance of PowerAlertContactMethod from a JSON string
power_alert_contact_method_instance = PowerAlertContactMethod.from_json(json)
# print the JSON string representation of the object
print(PowerAlertContactMethod.to_json())

# convert the object into a dict
power_alert_contact_method_dict = power_alert_contact_method_instance.to_dict()
# create an instance of PowerAlertContactMethod from a dict
power_alert_contact_method_from_dict = PowerAlertContactMethod.from_dict(power_alert_contact_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


