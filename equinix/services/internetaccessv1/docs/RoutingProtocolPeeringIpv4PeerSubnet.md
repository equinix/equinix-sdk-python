# RoutingProtocolPeeringIpv4PeerSubnet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prefix** | **str** | Subnet used for peering | 
**prefix_length** | **int** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_peering_ipv4_peer_subnet import RoutingProtocolPeeringIpv4PeerSubnet

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolPeeringIpv4PeerSubnet from a JSON string
routing_protocol_peering_ipv4_peer_subnet_instance = RoutingProtocolPeeringIpv4PeerSubnet.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolPeeringIpv4PeerSubnet.to_json())

# convert the object into a dict
routing_protocol_peering_ipv4_peer_subnet_dict = routing_protocol_peering_ipv4_peer_subnet_instance.to_dict()
# create an instance of RoutingProtocolPeeringIpv4PeerSubnet from a dict
routing_protocol_peering_ipv4_peer_subnet_from_dict = RoutingProtocolPeeringIpv4PeerSubnet.from_dict(routing_protocol_peering_ipv4_peer_subnet_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


