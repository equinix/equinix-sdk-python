# RoutingProtocolCustomerRouteIpv4


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | **str** | Provider Assigned (PA) means that Equinix will assign ip address space.  Provider Independent (PI) means that the API caller must supply ip address space. Allowed values: PA, PI  | 
**ip_block** | [**IpBlockReadModelIpv4**](IpBlockReadModelIpv4.md) |  | 
**prefix** | **str** | Subnet prefix | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_customer_route_ipv4 import RoutingProtocolCustomerRouteIpv4

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolCustomerRouteIpv4 from a JSON string
routing_protocol_customer_route_ipv4_instance = RoutingProtocolCustomerRouteIpv4.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolCustomerRouteIpv4.to_json())

# convert the object into a dict
routing_protocol_customer_route_ipv4_dict = routing_protocol_customer_route_ipv4_instance.to_dict()
# create an instance of RoutingProtocolCustomerRouteIpv4 from a dict
routing_protocol_customer_route_ipv4_from_dict = RoutingProtocolCustomerRouteIpv4.from_dict(routing_protocol_customer_route_ipv4_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


