# RoutingProtocolConfigurationIpPeering


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**vrrp_enabled** | **bool** |  | [optional] 
**peer_subnet** | [**RoutingProtocolConfigurationIpPeeringPeerSubnet**](RoutingProtocolConfigurationIpPeeringPeerSubnet.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration_ip_peering import RoutingProtocolConfigurationIpPeering

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfigurationIpPeering from a JSON string
routing_protocol_configuration_ip_peering_instance = RoutingProtocolConfigurationIpPeering.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfigurationIpPeering.to_json())

# convert the object into a dict
routing_protocol_configuration_ip_peering_dict = routing_protocol_configuration_ip_peering_instance.to_dict()
# create an instance of RoutingProtocolConfigurationIpPeering from a dict
routing_protocol_configuration_ip_peering_from_dict = RoutingProtocolConfigurationIpPeering.from_dict(routing_protocol_configuration_ip_peering_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


