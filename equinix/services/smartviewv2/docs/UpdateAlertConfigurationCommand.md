# UpdateAlertConfigurationCommand

Request payload for updating an existing power alert configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alert_configuration_uid** | **UUID** | Unique identifier of the power alert configuration to update | 
**state** | [**UpdateAlertConfigurationCommandState**](UpdateAlertConfigurationCommandState.md) |  | [optional] 
**condition** | [**PowerAlertCondition**](PowerAlertCondition.md) |  | [optional] 
**recipients** | [**List[PowerAlertRecipient]**](PowerAlertRecipient.md) | Updated list of recipients | [optional] 
**assets** | [**UpdateAlertConfigurationCommandAssets**](UpdateAlertConfigurationCommandAssets.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.update_alert_configuration_command import UpdateAlertConfigurationCommand

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateAlertConfigurationCommand from a JSON string
update_alert_configuration_command_instance = UpdateAlertConfigurationCommand.from_json(json)
# print the JSON string representation of the object
print(UpdateAlertConfigurationCommand.to_json())

# convert the object into a dict
update_alert_configuration_command_dict = update_alert_configuration_command_instance.to_dict()
# create an instance of UpdateAlertConfigurationCommand from a dict
update_alert_configuration_command_from_dict = UpdateAlertConfigurationCommand.from_dict(update_alert_configuration_command_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


