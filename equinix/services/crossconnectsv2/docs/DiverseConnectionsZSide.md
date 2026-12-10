# DiverseConnectionsZSide


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**patch_panel** | [**PatchPanel**](PatchPanel.md) |  | [optional] 
**connector_type** | [**ConnectorTypes**](ConnectorTypes.md) |  | [optional] 
**circuit_id** | **str** | Unique Circut ID for future reference | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.diverse_connections_z_side import DiverseConnectionsZSide

# TODO update the JSON string below
json = "{}"
# create an instance of DiverseConnectionsZSide from a JSON string
diverse_connections_z_side_instance = DiverseConnectionsZSide.from_json(json)
# print the JSON string representation of the object
print(DiverseConnectionsZSide.to_json())

# convert the object into a dict
diverse_connections_z_side_dict = diverse_connections_z_side_instance.to_dict()
# create an instance of DiverseConnectionsZSide from a dict
diverse_connections_z_side_from_dict = DiverseConnectionsZSide.from_dict(diverse_connections_z_side_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


