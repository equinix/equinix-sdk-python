# RoutingProtocolCustomerRouteIpv6


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | **object** |  | 
**prefix** | **str** | Subnet prefix  | [optional] 
**prefix_length** | **int** | Determines the size of ip subnet | 
**ip_block** | [**IpBlockReadModel**](IpBlockReadModel.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_customer_route_ipv6 import RoutingProtocolCustomerRouteIpv6

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolCustomerRouteIpv6 from a JSON string
routing_protocol_customer_route_ipv6_instance = RoutingProtocolCustomerRouteIpv6.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolCustomerRouteIpv6.to_json())

# convert the object into a dict
routing_protocol_customer_route_ipv6_dict = routing_protocol_customer_route_ipv6_instance.to_dict()
# create an instance of RoutingProtocolCustomerRouteIpv6 from a dict
routing_protocol_customer_route_ipv6_from_dict = RoutingProtocolCustomerRouteIpv6.from_dict(routing_protocol_customer_route_ipv6_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


