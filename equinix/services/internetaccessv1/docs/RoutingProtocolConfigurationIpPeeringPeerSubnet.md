# RoutingProtocolConfigurationIpPeeringPeerSubnet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prefix_length** | **int** |  | [optional] 
**quantity** | **int** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration_ip_peering_peer_subnet import RoutingProtocolConfigurationIpPeeringPeerSubnet

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfigurationIpPeeringPeerSubnet from a JSON string
routing_protocol_configuration_ip_peering_peer_subnet_instance = RoutingProtocolConfigurationIpPeeringPeerSubnet.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfigurationIpPeeringPeerSubnet.to_json())

# convert the object into a dict
routing_protocol_configuration_ip_peering_peer_subnet_dict = routing_protocol_configuration_ip_peering_peer_subnet_instance.to_dict()
# create an instance of RoutingProtocolConfigurationIpPeeringPeerSubnet from a dict
routing_protocol_configuration_ip_peering_peer_subnet_from_dict = RoutingProtocolConfigurationIpPeeringPeerSubnet.from_dict(routing_protocol_configuration_ip_peering_peer_subnet_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


