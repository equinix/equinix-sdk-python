# DiverseConnections

Diversified cross connect or redundant cross connect for the availability. If its a new redundant connection, A-Side and Z-Side is mandatory. If it is existing connection, Cross Connect serial number and type is mandatory.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**DiverseConnectionsType**](DiverseConnectionsType.md) |  | [optional] [default to DiverseConnectionsType.EXISTING]
**serial_number** | **str** | The serial number of Cross Connect is expecting when Diversified connection required from a previously provisioned connection | [optional] 
**a_side** | [**DiverseConnectionsASide**](DiverseConnectionsASide.md) |  | [optional] 
**z_side** | [**DiverseConnectionsZSide**](DiverseConnectionsZSide.md) |  | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.diverse_connections import DiverseConnections

# TODO update the JSON string below
json = "{}"
# create an instance of DiverseConnections from a JSON string
diverse_connections_instance = DiverseConnections.from_json(json)
# print the JSON string representation of the object
print(DiverseConnections.to_json())

# convert the object into a dict
diverse_connections_dict = diverse_connections_instance.to_dict()
# create an instance of DiverseConnections from a dict
diverse_connections_from_dict = DiverseConnections.from_dict(diverse_connections_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


