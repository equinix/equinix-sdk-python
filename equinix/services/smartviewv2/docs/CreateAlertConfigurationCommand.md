# CreateAlertConfigurationCommand

Request payload for creating a new power alert configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_no** | **str** | Customer account number | 
**ibx** | **str** | IBX code where the alert should be monitored | 
**section** | **str** | Section type for the alert. Use POWER for power-related alerts. | 
**condition** | [**PowerAlertCondition**](PowerAlertCondition.md) |  | 
**recipients** | [**List[PowerAlertRecipient]**](PowerAlertRecipient.md) | List of recipients to be notified when the alert condition is met | 
**assets** | [**CreateAlertConfigurationCommandAssets**](CreateAlertConfigurationCommandAssets.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.create_alert_configuration_command import CreateAlertConfigurationCommand

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAlertConfigurationCommand from a JSON string
create_alert_configuration_command_instance = CreateAlertConfigurationCommand.from_json(json)
# print the JSON string representation of the object
print(CreateAlertConfigurationCommand.to_json())

# convert the object into a dict
create_alert_configuration_command_dict = create_alert_configuration_command_instance.to_dict()
# create an instance of CreateAlertConfigurationCommand from a dict
create_alert_configuration_command_from_dict = CreateAlertConfigurationCommand.from_dict(create_alert_configuration_command_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


