# PatchPanel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Patch panel identifier. | 
**cabinet_space_id** | **str** | Cabinet space identifier. | 
**cage_space_id** | **str** | Cage space identifier. | 
**location** | [**Location**](Location.md) |  | 

## Example

```python
from equinix.services.diloav1.models.patch_panel import PatchPanel

# TODO update the JSON string below
json = "{}"
# create an instance of PatchPanel from a JSON string
patch_panel_instance = PatchPanel.from_json(json)
# print the JSON string representation of the object
print(PatchPanel.to_json())

# convert the object into a dict
patch_panel_dict = patch_panel_instance.to_dict()
# create an instance of PatchPanel from a dict
patch_panel_from_dict = PatchPanel.from_dict(patch_panel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


