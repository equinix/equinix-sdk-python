# RoutingProtocolIpv4


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_routes** | [**List[RoutingProtocolCustomerRouteIpv4]**](RoutingProtocolCustomerRouteIpv4.md) |  | 
**peerings** | [**List[RoutingProtocolPeeringIpv4]**](RoutingProtocolPeeringIpv4.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_ipv4 import RoutingProtocolIpv4

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolIpv4 from a JSON string
routing_protocol_ipv4_instance = RoutingProtocolIpv4.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolIpv4.to_json())

# convert the object into a dict
routing_protocol_ipv4_dict = routing_protocol_ipv4_instance.to_dict()
# create an instance of RoutingProtocolIpv4 from a dict
routing_protocol_ipv4_from_dict = RoutingProtocolIpv4.from_dict(routing_protocol_ipv4_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


