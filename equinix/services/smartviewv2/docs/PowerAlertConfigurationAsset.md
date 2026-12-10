# PowerAlertConfigurationAsset

An asset included in a power alert configuration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_id** | **str** | Unique identifier of the asset (e.g., cage, cabinet, or circuit ID) | [optional] 
**asset_name** | **str** | Display name of the asset | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_alert_configuration_asset import PowerAlertConfigurationAsset

# TODO update the JSON string below
json = "{}"
# create an instance of PowerAlertConfigurationAsset from a JSON string
power_alert_configuration_asset_instance = PowerAlertConfigurationAsset.from_json(json)
# print the JSON string representation of the object
print(PowerAlertConfigurationAsset.to_json())

# convert the object into a dict
power_alert_configuration_asset_dict = power_alert_configuration_asset_instance.to_dict()
# create an instance of PowerAlertConfigurationAsset from a dict
power_alert_configuration_asset_from_dict = PowerAlertConfigurationAsset.from_dict(power_alert_configuration_asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


