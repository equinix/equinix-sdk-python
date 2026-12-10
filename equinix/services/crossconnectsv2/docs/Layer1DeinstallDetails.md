# Layer1DeinstallDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset_id** | **str** | Asset ID of the cross connect you wish to de-install | 
**proceed_with_live_traffic** | **bool** | When &#x60;true&#x60;, Equinix will proceed with deinstallation request despite detecting live traffic. | [optional] 
**patch_equipment** | [**Layer1DeinstallDetailsPatchEquipment**](Layer1DeinstallDetailsPatchEquipment.md) |  | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.layer1_deinstall_details import Layer1DeinstallDetails

# TODO update the JSON string below
json = "{}"
# create an instance of Layer1DeinstallDetails from a JSON string
layer1_deinstall_details_instance = Layer1DeinstallDetails.from_json(json)
# print the JSON string representation of the object
print(Layer1DeinstallDetails.to_json())

# convert the object into a dict
layer1_deinstall_details_dict = layer1_deinstall_details_instance.to_dict()
# create an instance of Layer1DeinstallDetails from a dict
layer1_deinstall_details_from_dict = Layer1DeinstallDetails.from_dict(layer1_deinstall_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


