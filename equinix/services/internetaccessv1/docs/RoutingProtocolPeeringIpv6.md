# RoutingProtocolPeeringIpv6


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connections** | [**List[RoutingProtocolPeeringConnectionItem]**](RoutingProtocolPeeringConnectionItem.md) |  | [optional] 
**customer_peer_ips** | **List[str]** |  | [optional] 
**peer_subnet** | [**RoutingProtocolPeeringIpv6PeerSubnet**](RoutingProtocolPeeringIpv6PeerSubnet.md) |  | 
**vrrp_enabled** | **bool** | Indicates if VRRP is enabled. | 
**equinix_peer_ips** | **List[str]** |  | 
**equinix_vrrpip** | **str** |  | [optional] 
**customer_vrrpip** | **str** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_peering_ipv6 import RoutingProtocolPeeringIpv6

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolPeeringIpv6 from a JSON string
routing_protocol_peering_ipv6_instance = RoutingProtocolPeeringIpv6.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolPeeringIpv6.to_json())

# convert the object into a dict
routing_protocol_peering_ipv6_dict = routing_protocol_peering_ipv6_instance.to_dict()
# create an instance of RoutingProtocolPeeringIpv6 from a dict
routing_protocol_peering_ipv6_from_dict = RoutingProtocolPeeringIpv6.from_dict(routing_protocol_peering_ipv6_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


