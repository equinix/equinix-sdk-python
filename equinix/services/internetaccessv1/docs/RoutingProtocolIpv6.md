# RoutingProtocolIpv6


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_routes** | [**List[RoutingProtocolCustomerRouteIpv6]**](RoutingProtocolCustomerRouteIpv6.md) |  | 
**peerings** | [**List[RoutingProtocolPeeringIpv6]**](RoutingProtocolPeeringIpv6.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_ipv6 import RoutingProtocolIpv6

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolIpv6 from a JSON string
routing_protocol_ipv6_instance = RoutingProtocolIpv6.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolIpv6.to_json())

# convert the object into a dict
routing_protocol_ipv6_dict = routing_protocol_ipv6_instance.to_dict()
# create an instance of RoutingProtocolIpv6 from a dict
routing_protocol_ipv6_from_dict = RoutingProtocolIpv6.from_dict(routing_protocol_ipv6_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


