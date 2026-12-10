# RoutingProtocolCustomerRouteIpv6PA


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | **str** |  | [default to 'PA']
**ip_block** | [**IpBlockReadModelIpv6**](IpBlockReadModelIpv6.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_customer_route_ipv6_pa import RoutingProtocolCustomerRouteIpv6PA

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolCustomerRouteIpv6PA from a JSON string
routing_protocol_customer_route_ipv6_pa_instance = RoutingProtocolCustomerRouteIpv6PA.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolCustomerRouteIpv6PA.to_json())

# convert the object into a dict
routing_protocol_customer_route_ipv6_pa_dict = routing_protocol_customer_route_ipv6_pa_instance.to_dict()
# create an instance of RoutingProtocolCustomerRouteIpv6PA from a dict
routing_protocol_customer_route_ipv6_pa_from_dict = RoutingProtocolCustomerRouteIpv6PA.from_dict(routing_protocol_customer_route_ipv6_pa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


