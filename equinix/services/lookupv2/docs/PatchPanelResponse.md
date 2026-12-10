# PatchPanelResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patch_panel_id** | **str** | Patch panel unique ID / serial number | [optional] 
**available_port_count** | **float** | Available ports for use | [optional] 
**patch_panel_reference_id** | **str** | Unique reference ID associated with patch panel | [optional] 
**ifc_enabled** | **bool** | Patch panel will support only intra facility when &#x60;true&#x60; | [optional] [default to False]
**provisioning_type** | [**PatchPanelDetailsProvisioningType**](PatchPanelDetailsProvisioningType.md) |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.patch_panel_response import PatchPanelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PatchPanelResponse from a JSON string
patch_panel_response_instance = PatchPanelResponse.from_json(json)
# print the JSON string representation of the object
print(PatchPanelResponse.to_json())

# convert the object into a dict
patch_panel_response_dict = patch_panel_response_instance.to_dict()
# create an instance of PatchPanelResponse from a dict
patch_panel_response_from_dict = PatchPanelResponse.from_dict(patch_panel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


