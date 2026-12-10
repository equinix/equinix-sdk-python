# ASide

A-Side source patch panel to establish connection to another customer. Connections Service , Media Type and Protocol Type is mandatory to establish new connection. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patch_panel** | [**PatchPanel**](PatchPanel.md) |  | 
**connection_service** | [**ConnectionServices**](ConnectionServices.md) |  | 
**media_type** | [**MediaTypes**](MediaTypes.md) |  | 
**protocol_type** | [**ProtocolTypes**](ProtocolTypes.md) |  | 
**connector_type** | [**ConnectorTypes**](ConnectorTypes.md) |  | 
**media_converter_required** | **bool** | When &#x60;false&#x60;, Equinix will not proceed with cross connect installation that requires media conversion | [optional] 
**ifc_circuit_count** | **int** | Use this field to request an intra-facility cable IFC with this order. Note that there might be a delay in fulfilment of Cross Connect as it is pending intra facility cabling | [optional] 
**patch_equipment** | [**PatchEquipment**](PatchEquipment.md) |  | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.a_side import ASide

# TODO update the JSON string below
json = "{}"
# create an instance of ASide from a JSON string
a_side_instance = ASide.from_json(json)
# print the JSON string representation of the object
print(ASide.to_json())

# convert the object into a dict
a_side_dict = a_side_instance.to_dict()
# create an instance of ASide from a dict
a_side_from_dict = ASide.from_dict(a_side_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


