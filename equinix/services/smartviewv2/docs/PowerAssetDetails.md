# PowerAssetDetails

asset details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | asset id | 
**type** | **str** | asset type | 

## Example

```python
from equinix.services.smartviewv2.models.power_asset_details import PowerAssetDetails

# TODO update the JSON string below
json = "{}"
# create an instance of PowerAssetDetails from a JSON string
power_asset_details_instance = PowerAssetDetails.from_json(json)
# print the JSON string representation of the object
print(PowerAssetDetails.to_json())

# convert the object into a dict
power_asset_details_dict = power_asset_details_instance.to_dict()
# create an instance of PowerAssetDetails from a dict
power_asset_details_from_dict = PowerAssetDetails.from_dict(power_asset_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


