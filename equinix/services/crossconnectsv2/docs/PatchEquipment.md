# PatchEquipment

Patch equipment is chargeable as an additional service. This request will enable Equinix to install the cross connect from demarcation panel to your equipment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cabinet_id** | **str** | Device Cabinet Id. The cabinet for patching must belong to the specific cage defined in the A-side details. | 
**connector_type** | **str** | Device Connector Type to facilitate cross connection.  | 
**details** | **str** | Provide additional information to facilitate patch equipment connection | 
**port** | **float** | Device port number to be connected | 

## Example

```python
from equinix.services.crossconnectsv2.models.patch_equipment import PatchEquipment

# TODO update the JSON string below
json = "{}"
# create an instance of PatchEquipment from a JSON string
patch_equipment_instance = PatchEquipment.from_json(json)
# print the JSON string representation of the object
print(PatchEquipment.to_json())

# convert the object into a dict
patch_equipment_dict = patch_equipment_instance.to_dict()
# create an instance of PatchEquipment from a dict
patch_equipment_from_dict = PatchEquipment.from_dict(patch_equipment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


