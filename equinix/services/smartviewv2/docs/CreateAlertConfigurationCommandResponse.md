# CreateAlertConfigurationCommandResponse

Response returned after successfully creating a power alert configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alert_configuration_uid** | **UUID** | Unique identifier of the newly created power alert configuration | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.create_alert_configuration_command_response import CreateAlertConfigurationCommandResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAlertConfigurationCommandResponse from a JSON string
create_alert_configuration_command_response_instance = CreateAlertConfigurationCommandResponse.from_json(json)
# print the JSON string representation of the object
print(CreateAlertConfigurationCommandResponse.to_json())

# convert the object into a dict
create_alert_configuration_command_response_dict = create_alert_configuration_command_response_instance.to_dict()
# create an instance of CreateAlertConfigurationCommandResponse from a dict
create_alert_configuration_command_response_from_dict = CreateAlertConfigurationCommandResponse.from_dict(create_alert_configuration_command_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


