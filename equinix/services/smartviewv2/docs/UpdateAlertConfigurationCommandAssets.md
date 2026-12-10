# UpdateAlertConfigurationCommandAssets

Updated assets to monitor, scoped by level type (CAGE, CABINET, CIRCUIT)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cage** | [**List[PowerAlertConfigurationAsset]**](PowerAlertConfigurationAsset.md) |  | [optional] 
**cabinet** | [**List[PowerAlertConfigurationAsset]**](PowerAlertConfigurationAsset.md) |  | [optional] 
**circuit** | [**List[PowerAlertConfigurationAsset]**](PowerAlertConfigurationAsset.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.update_alert_configuration_command_assets import UpdateAlertConfigurationCommandAssets

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateAlertConfigurationCommandAssets from a JSON string
update_alert_configuration_command_assets_instance = UpdateAlertConfigurationCommandAssets.from_json(json)
# print the JSON string representation of the object
print(UpdateAlertConfigurationCommandAssets.to_json())

# convert the object into a dict
update_alert_configuration_command_assets_dict = update_alert_configuration_command_assets_instance.to_dict()
# create an instance of UpdateAlertConfigurationCommandAssets from a dict
update_alert_configuration_command_assets_from_dict = UpdateAlertConfigurationCommandAssets.from_dict(update_alert_configuration_command_assets_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


