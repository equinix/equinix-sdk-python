# AssetForAssetAPI


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_id** | [**AssetForAssetAPIAssetId**](AssetForAssetAPIAssetId.md) |  | [optional] 
**ibx** | [**AssetForAssetAPIIbx**](AssetForAssetAPIIbx.md) |  | [optional] 
**alarm_status** | [**AssetForAssetAPIAlarmStatus**](AssetForAssetAPIAlarmStatus.md) |  | [optional] 
**resiliency_status** | [**AssetForAssetAPIResiliencyStatus**](AssetForAssetAPIResiliencyStatus.md) |  | [optional] 
**alarm_last_triggered_time** | **str** | datetime when the latest alarm on the asset was triggered | [optional] 
**alarm_last_cleared_time** | **str** | datetime when the latest alarm on the asset was cleared | [optional] 
**primary_parent_asset** | [**AssetForAssetAPIPrimaryParentAsset**](AssetForAssetAPIPrimaryParentAsset.md) |  | [optional] 
**alternate_parent_asset** | [**AssetForAssetAPIAlternateParentAsset**](AssetForAssetAPIAlternateParentAsset.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset_for_asset_api import AssetForAssetAPI

# TODO update the JSON string below
json = "{}"
# create an instance of AssetForAssetAPI from a JSON string
asset_for_asset_api_instance = AssetForAssetAPI.from_json(json)
# print the JSON string representation of the object
print(AssetForAssetAPI.to_json())

# convert the object into a dict
asset_for_asset_api_dict = asset_for_asset_api_instance.to_dict()
# create an instance of AssetForAssetAPI from a dict
asset_for_asset_api_from_dict = AssetForAssetAPI.from_dict(asset_for_asset_api_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


