# AlertConfigurationReadModelCreator

Information about the user who created the configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_no** | **str** | Account number of the creator | [optional] 
**ucm_id** | **str** | UCM ID of the creator | [optional] 
**account_name** | **str** | Account name of the creator | [optional] 
**user_key** | **str** | User key of the creator | [optional] 
**email** | **str** | Email address of the creator | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_configuration_read_model_creator import AlertConfigurationReadModelCreator

# TODO update the JSON string below
json = "{}"
# create an instance of AlertConfigurationReadModelCreator from a JSON string
alert_configuration_read_model_creator_instance = AlertConfigurationReadModelCreator.from_json(json)
# print the JSON string representation of the object
print(AlertConfigurationReadModelCreator.to_json())

# convert the object into a dict
alert_configuration_read_model_creator_dict = alert_configuration_read_model_creator_instance.to_dict()
# create an instance of AlertConfigurationReadModelCreator from a dict
alert_configuration_read_model_creator_from_dict = AlertConfigurationReadModelCreator.from_dict(alert_configuration_read_model_creator_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


