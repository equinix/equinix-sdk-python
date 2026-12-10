# DiverseConnectionsASide


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patch_panel** | [**PatchPanel**](PatchPanel.md) |  | [optional] 
**connector_type** | [**ConnectorTypes**](ConnectorTypes.md) |  | [optional] 
**media_converter_required** | **bool** | ASide media Converter Required | [optional] [default to False]
**ifc_circuit_count** | **int** | Use this field to request an intra-facility cable IFC with this order. Note that there might be a delay in fulfilment of Cross Connect as it is pending intra facility cabling | [optional] 
**patch_equipment** | [**PatchEquipment**](PatchEquipment.md) |  | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.diverse_connections_a_side import DiverseConnectionsASide

# TODO update the JSON string below
json = "{}"
# create an instance of DiverseConnectionsASide from a JSON string
diverse_connections_a_side_instance = DiverseConnectionsASide.from_json(json)
# print the JSON string representation of the object
print(DiverseConnectionsASide.to_json())

# convert the object into a dict
diverse_connections_a_side_dict = diverse_connections_a_side_instance.to_dict()
# create an instance of DiverseConnectionsASide from a dict
diverse_connections_a_side_from_dict = DiverseConnectionsASide.from_dict(diverse_connections_a_side_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


