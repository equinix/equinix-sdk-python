# CreateAlertConfigurationCommandAssets

Assets to monitor, scoped by level type (CAGE, CABINET, CIRCUIT)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cage** | [**List[PowerAlertConfigurationAsset]**](PowerAlertConfigurationAsset.md) | List of cage assets to monitor | [optional] 
**cabinet** | [**List[PowerAlertConfigurationAsset]**](PowerAlertConfigurationAsset.md) | List of cabinet assets to monitor | [optional] 
**circuit** | [**List[PowerAlertConfigurationAsset]**](PowerAlertConfigurationAsset.md) | List of circuit assets to monitor | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.create_alert_configuration_command_assets import CreateAlertConfigurationCommandAssets

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAlertConfigurationCommandAssets from a JSON string
create_alert_configuration_command_assets_instance = CreateAlertConfigurationCommandAssets.from_json(json)
# print the JSON string representation of the object
print(CreateAlertConfigurationCommandAssets.to_json())

# convert the object into a dict
create_alert_configuration_command_assets_dict = create_alert_configuration_command_assets_instance.to_dict()
# create an instance of CreateAlertConfigurationCommandAssets from a dict
create_alert_configuration_command_assets_from_dict = CreateAlertConfigurationCommandAssets.from_dict(create_alert_configuration_command_assets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


