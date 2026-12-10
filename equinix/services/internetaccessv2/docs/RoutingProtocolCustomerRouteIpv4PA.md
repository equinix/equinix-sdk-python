# RoutingProtocolCustomerRouteIpv4PA


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | **str** |  | [default to 'PA']
**ip_block** | [**IpBlockReadModelIpv4**](IpBlockReadModelIpv4.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_customer_route_ipv4_pa import RoutingProtocolCustomerRouteIpv4PA

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolCustomerRouteIpv4PA from a JSON string
routing_protocol_customer_route_ipv4_pa_instance = RoutingProtocolCustomerRouteIpv4PA.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolCustomerRouteIpv4PA.to_json())

# convert the object into a dict
routing_protocol_customer_route_ipv4_pa_dict = routing_protocol_customer_route_ipv4_pa_instance.to_dict()
# create an instance of RoutingProtocolCustomerRouteIpv4PA from a dict
routing_protocol_customer_route_ipv4_pa_from_dict = RoutingProtocolCustomerRouteIpv4PA.from_dict(routing_protocol_customer_route_ipv4_pa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


