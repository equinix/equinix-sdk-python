# HierarchyNodeForAssetAPIPayLoad


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cages** | [**List[Cages]**](Cages.md) |  | [optional] 
**circuits** | [**List[CircuitsMapWithCage]**](CircuitsMapWithCage.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.hierarchy_node_for_asset_api_pay_load import HierarchyNodeForAssetAPIPayLoad

# TODO update the JSON string below
json = "{}"
# create an instance of HierarchyNodeForAssetAPIPayLoad from a JSON string
hierarchy_node_for_asset_api_pay_load_instance = HierarchyNodeForAssetAPIPayLoad.from_json(json)
# print the JSON string representation of the object
print(HierarchyNodeForAssetAPIPayLoad.to_json())

# convert the object into a dict
hierarchy_node_for_asset_api_pay_load_dict = hierarchy_node_for_asset_api_pay_load_instance.to_dict()
# create an instance of HierarchyNodeForAssetAPIPayLoad from a dict
hierarchy_node_for_asset_api_pay_load_from_dict = HierarchyNodeForAssetAPIPayLoad.from_dict(hierarchy_node_for_asset_api_pay_load_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


