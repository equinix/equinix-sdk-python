# PatchPanel

The patch panel is a device which has a series of connector ports.  This device is to identify the source and destination location to connect. Patch Panel can be installed with a cabinet.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Patch Panel ID | 
**port_a** | **float** | Specify the desired port number for port A. When ports are not selected, next available ports will be used | [optional] 
**port_b** | **float** | Specify the desired port number for port B. When ports are not selected, next available ports will be used. If no selection is required, use value of &#x60;-1&#x60; | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.patch_panel import PatchPanel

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


