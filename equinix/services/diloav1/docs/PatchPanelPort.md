# PatchPanelPort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**circuit_id** | **str** | Optional, customer-defined Cross Connect instance identifier. | [optional] 
**connector_type** | **str** | Patch panel connector type. | 
**patch_panel** | [**PatchPanel**](PatchPanel.md) |  | 
**port_a** | **int** | Port A | 
**port_b** | **int** | Port B | [optional] 

## Example

```python
from equinix.services.diloav1.models.patch_panel_port import PatchPanelPort

# TODO update the JSON string below
json = "{}"
# create an instance of PatchPanelPort from a JSON string
patch_panel_port_instance = PatchPanelPort.from_json(json)
# print the JSON string representation of the object
print(PatchPanelPort.to_json())

# convert the object into a dict
patch_panel_port_dict = patch_panel_port_instance.to_dict()
# create an instance of PatchPanelPort from a dict
patch_panel_port_from_dict = PatchPanelPort.from_dict(patch_panel_port_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


