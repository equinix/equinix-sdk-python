# CreatePatchPanelPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connector_type** | **str** | Patch panel connector type. | 
**circuit_id** | **str** | Optional, customer-defined Cross Connect instance identifier. | [optional] 
**patch_panel_id** | **str** | Patch panel identifier. | 
**port_a** | **int** | Port A | 
**port_b** | **int** | Port B | [optional] 

## Example

```python
from equinix.services.diloav1.models.create_patch_panel_port import CreatePatchPanelPort

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePatchPanelPort from a JSON string
create_patch_panel_port_instance = CreatePatchPanelPort.from_json(json)
# print the JSON string representation of the object
print(CreatePatchPanelPort.to_json())

# convert the object into a dict
create_patch_panel_port_dict = create_patch_panel_port_instance.to_dict()
# create an instance of CreatePatchPanelPort from a dict
create_patch_panel_port_from_dict = CreatePatchPanelPort.from_dict(create_patch_panel_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


