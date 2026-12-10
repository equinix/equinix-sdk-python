# Asset

Asset messages provide the latest readings for environmental, electrical, and mechanical assets within an IBX

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** |  | 
**ibx** | **List[str]** |  | 
**asset_classification** | [**List[AssetAssetClassificationInner]**](AssetAssetClassificationInner.md) | Asset Classification value if specified, otherwise all allowable classifications | [optional] 
**asset_id** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.asset import Asset

# TODO update the JSON string below
json = "{}"
# create an instance of Asset from a JSON string
asset_instance = Asset.from_json(json)
# print the JSON string representation of the object
print(Asset.to_json())

# convert the object into a dict
asset_dict = asset_instance.to_dict()
# create an instance of Asset from a dict
asset_from_dict = Asset.from_dict(asset_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


