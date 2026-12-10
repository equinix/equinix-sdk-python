# HierarchyNodeForAssetAPI


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pay_load** | [**HierarchyNodeForAssetAPIPayLoad**](HierarchyNodeForAssetAPIPayLoad.md) |  | [optional] 
**status** | [**AssetDetailsGetResponseStatus**](AssetDetailsGetResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.hierarchy_node_for_asset_api import HierarchyNodeForAssetAPI

# TODO update the JSON string below
json = "{}"
# create an instance of HierarchyNodeForAssetAPI from a JSON string
hierarchy_node_for_asset_api_instance = HierarchyNodeForAssetAPI.from_json(json)
# print the JSON string representation of the object
print(HierarchyNodeForAssetAPI.to_json())

# convert the object into a dict
hierarchy_node_for_asset_api_dict = hierarchy_node_for_asset_api_instance.to_dict()
# create an instance of HierarchyNodeForAssetAPI from a dict
hierarchy_node_for_asset_api_from_dict = HierarchyNodeForAssetAPI.from_dict(hierarchy_node_for_asset_api_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


