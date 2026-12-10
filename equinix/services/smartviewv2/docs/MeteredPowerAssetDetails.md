# MeteredPowerAssetDetails

asset details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | asset id | 
**type** | **str** | asset type | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.metered_power_asset_details import MeteredPowerAssetDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MeteredPowerAssetDetails from a JSON string
metered_power_asset_details_instance = MeteredPowerAssetDetails.from_json(json)
# print the JSON string representation of the object
print(MeteredPowerAssetDetails.to_json())

# convert the object into a dict
metered_power_asset_details_dict = metered_power_asset_details_instance.to_dict()
# create an instance of MeteredPowerAssetDetails from a dict
metered_power_asset_details_from_dict = MeteredPowerAssetDetails.from_dict(metered_power_asset_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


