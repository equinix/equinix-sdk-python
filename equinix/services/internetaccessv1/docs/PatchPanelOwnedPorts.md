# PatchPanelOwnedPorts


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **int** |  | [optional] 
**ownership_type** | [**PatchPanelOwnedPortsOwnershipType**](PatchPanelOwnedPortsOwnershipType.md) |  | 
**owner_type** | [**PatchPanelOwnedPortsOwnerType**](PatchPanelOwnedPortsOwnerType.md) |  | [optional] 
**owner_uuid** | **float** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.patch_panel_owned_ports import PatchPanelOwnedPorts

# TODO update the JSON string below
json = "{}"
# create an instance of PatchPanelOwnedPorts from a JSON string
patch_panel_owned_ports_instance = PatchPanelOwnedPorts.from_json(json)
# print the JSON string representation of the object
print(PatchPanelOwnedPorts.to_json())

# convert the object into a dict
patch_panel_owned_ports_dict = patch_panel_owned_ports_instance.to_dict()
# create an instance of PatchPanelOwnedPorts from a dict
patch_panel_owned_ports_from_dict = PatchPanelOwnedPorts.from_dict(patch_panel_owned_ports_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


