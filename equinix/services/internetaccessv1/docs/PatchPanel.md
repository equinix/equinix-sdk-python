# PatchPanel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **str** |  | 
**customer_ref_number** | **str** |  | [optional] 
**type** | [**PatchPanelType**](PatchPanelType.md) |  | 
**prewired** | **bool** |  | 
**available_ports_count** | **int** |  | [optional] 
**available_ports** | **List[int]** |  | 
**owned_ports_count** | **int** |  | [optional] 
**owned_ports** | [**List[PatchPanelOwnedPorts]**](PatchPanelOwnedPorts.md) |  | 
**media_types** | **List[str]** |  | 
**dedicated_media_type** | **str** |  | 
**cage** | [**CageRef**](CageRef.md) |  | 
**cabinet** | [**CabinetRef**](CabinetRef.md) |  | 
**location** | [**Location**](Location.md) |  | 
**account** | [**SecureCageAccount**](SecureCageAccount.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.patch_panel import PatchPanel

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


