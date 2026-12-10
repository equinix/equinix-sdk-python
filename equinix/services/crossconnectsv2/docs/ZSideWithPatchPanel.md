# ZSideWithPatchPanel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connector_type** | [**ConnectorTypes**](ConnectorTypes.md) |  | 
**patch_panel** | [**PatchPanel**](PatchPanel.md) |  | 
**circuit_id** | **str** | Customer or carrier circuit ID cable reference number for verification purposes. | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.z_side_with_patch_panel import ZSideWithPatchPanel

# TODO update the JSON string below
json = "{}"
# create an instance of ZSideWithPatchPanel from a JSON string
z_side_with_patch_panel_instance = ZSideWithPatchPanel.from_json(json)
# print the JSON string representation of the object
print(ZSideWithPatchPanel.to_json())

# convert the object into a dict
z_side_with_patch_panel_dict = z_side_with_patch_panel_instance.to_dict()
# create an instance of ZSideWithPatchPanel from a dict
z_side_with_patch_panel_from_dict = ZSideWithPatchPanel.from_dict(z_side_with_patch_panel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


