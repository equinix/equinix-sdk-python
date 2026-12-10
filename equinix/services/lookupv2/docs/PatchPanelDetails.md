# PatchPanelDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patch_panel_id** | **str** | Patch panel ID / serial number | [optional] 
**ibx** | **str** | IBX location code | [optional] 
**cage_id** | **str** | Cage ID | [optional] 
**cabinet_id** | **str** | Cabinet ID | [optional] 
**account_number** | **str** | Customer cage account number | [optional] 
**account_name** | **str** | Customer cage account name | [optional] 
**dedicated_media_type** | **str** | Type of dedicated media | [optional] 
**pre_wired** | **bool** | Prewired status of cross connects. When &#x60;true&#x60;, cross connects are prewired | [optional] 
**type** | [**PatchPanelDetailsType**](PatchPanelDetailsType.md) |  | [optional] 
**ifc_enabled** | **bool** | Identifies if intra-facility cable (IFC) connection is required for patch panel. When &#x60;true&#x60;, IFC connection is required. | [optional] 
**rack_locations** | **str** | Rack location of patch panel | [optional] 
**install_locations** | [**PatchPanelDetailsInstallLocations**](PatchPanelDetailsInstallLocations.md) |  | [optional] 
**installation_required** | **bool** | If &#x60;true&#x60;, Equinix will install cross connect from demarcation panel to customer equipment.  | [optional] [default to False]
**circuit_available** | **bool** | if &#x60;true&#x60;, circuits are available for patch panel | [optional] [default to False]
**available_ports** | **List[float]** | Individually identified ports that are available out of the total number of ports. | [optional] 
**connection_services** | [**List[ConnectionServicesDetailsInner]**](ConnectionServicesDetailsInner.md) |  | [optional] 
**used_ports_details** | [**List[UserPortDetails]**](UserPortDetails.md) |  | [optional] 
**provisioning_type** | [**PatchPanelDetailsProvisioningType**](PatchPanelDetailsProvisioningType.md) |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.patch_panel_details import PatchPanelDetails

# TODO update the JSON string below
json = "{}"
# create an instance of PatchPanelDetails from a JSON string
patch_panel_details_instance = PatchPanelDetails.from_json(json)
# print the JSON string representation of the object
print(PatchPanelDetails.to_json())

# convert the object into a dict
patch_panel_details_dict = patch_panel_details_instance.to_dict()
# create an instance of PatchPanelDetails from a dict
patch_panel_details_from_dict = PatchPanelDetails.from_dict(patch_panel_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


