# Layer1DeinstallDetailsPatchEquipment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cabinet_id** | **str** | The cabinet to remove patch cable from | 
**details** | **str** | Provide additional information to facilitate patch equipment removal | 
**port** | **float** | Device port number to be removed | 

## Example

```python
from equinix.services.crossconnectsv2.models.layer1_deinstall_details_patch_equipment import Layer1DeinstallDetailsPatchEquipment

# TODO update the JSON string below
json = "{}"
# create an instance of Layer1DeinstallDetailsPatchEquipment from a JSON string
layer1_deinstall_details_patch_equipment_instance = Layer1DeinstallDetailsPatchEquipment.from_json(json)
# print the JSON string representation of the object
print(Layer1DeinstallDetailsPatchEquipment.to_json())

# convert the object into a dict
layer1_deinstall_details_patch_equipment_dict = layer1_deinstall_details_patch_equipment_instance.to_dict()
# create an instance of Layer1DeinstallDetailsPatchEquipment from a dict
layer1_deinstall_details_patch_equipment_from_dict = Layer1DeinstallDetailsPatchEquipment.from_dict(layer1_deinstall_details_patch_equipment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


