# RoutingProtocolCustomerRouteIpv6PI


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | **str** |  | [default to 'PI']
**prefix** | **str** | Subnet prefix | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_customer_route_ipv6_pi import RoutingProtocolCustomerRouteIpv6PI

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolCustomerRouteIpv6PI from a JSON string
routing_protocol_customer_route_ipv6_pi_instance = RoutingProtocolCustomerRouteIpv6PI.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolCustomerRouteIpv6PI.to_json())

# convert the object into a dict
routing_protocol_customer_route_ipv6_pi_dict = routing_protocol_customer_route_ipv6_pi_instance.to_dict()
# create an instance of RoutingProtocolCustomerRouteIpv6PI from a dict
routing_protocol_customer_route_ipv6_pi_from_dict = RoutingProtocolCustomerRouteIpv6PI.from_dict(routing_protocol_customer_route_ipv6_pi_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


