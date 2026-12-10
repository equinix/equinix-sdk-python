# PowerAlertRecipient

A recipient to be notified when a power alert condition is met

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** | First name of the recipient | [optional] 
**last_name** | **str** | Last name of the recipient | [optional] 
**sms** | [**PowerAlertContactMethod**](PowerAlertContactMethod.md) |  | [optional] 
**email** | [**PowerAlertContactMethod**](PowerAlertContactMethod.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_alert_recipient import PowerAlertRecipient

# TODO update the JSON string below
json = "{}"
# create an instance of PowerAlertRecipient from a JSON string
power_alert_recipient_instance = PowerAlertRecipient.from_json(json)
# print the JSON string representation of the object
print(PowerAlertRecipient.to_json())

# convert the object into a dict
power_alert_recipient_dict = power_alert_recipient_instance.to_dict()
# create an instance of PowerAlertRecipient from a dict
power_alert_recipient_from_dict = PowerAlertRecipient.from_dict(power_alert_recipient_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


