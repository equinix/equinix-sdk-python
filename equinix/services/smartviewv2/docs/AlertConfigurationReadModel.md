# AlertConfigurationReadModel

Represents a single power alert configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alert_configuration_uid** | **UUID** | Unique identifier of the alert configuration | [optional] 
**ibx** | **str** | IBX code associated with the alert configuration | [optional] 
**state** | [**AlertConfigurationReadModelState**](AlertConfigurationReadModelState.md) |  | [optional] 
**section** | **str** | Section type of the alert configuration | [optional] 
**source** | **str** | Source system that created the configuration | [optional] 
**condition** | [**PowerAlertCondition**](PowerAlertCondition.md) |  | [optional] 
**recipients** | [**List[PowerAlertRecipient]**](PowerAlertRecipient.md) | List of configured notification recipients | [optional] 
**creator** | [**AlertConfigurationReadModelCreator**](AlertConfigurationReadModelCreator.md) |  | [optional] 
**created_on** | **datetime** | Timestamp when the configuration was created | [optional] 
**updated_on** | **datetime** | Timestamp when the configuration was last updated | [optional] 
**assets** | **Dict[str, List[PowerAlertConfigurationAsset]]** | Assets being monitored, keyed by level type (CAGE, CABINET, CIRCUIT) | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_configuration_read_model import AlertConfigurationReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of AlertConfigurationReadModel from a JSON string
alert_configuration_read_model_instance = AlertConfigurationReadModel.from_json(json)
# print the JSON string representation of the object
print(AlertConfigurationReadModel.to_json())

# convert the object into a dict
alert_configuration_read_model_dict = alert_configuration_read_model_instance.to_dict()
# create an instance of AlertConfigurationReadModel from a dict
alert_configuration_read_model_from_dict = AlertConfigurationReadModel.from_dict(alert_configuration_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


