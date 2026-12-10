# RoutingProtocolCustomerRouteIpBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | **str** | Provider Assigned (PA) means that Equinix will assign ip address space.  Provider Independent (PI) means that the API caller must supply ip address space. Allowed values: PA, PI  | 

## Example

```python
from equinix.services.internetaccessv2.models.routing_protocol_customer_route_ip_base import RoutingProtocolCustomerRouteIpBase

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolCustomerRouteIpBase from a JSON string
routing_protocol_customer_route_ip_base_instance = RoutingProtocolCustomerRouteIpBase.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolCustomerRouteIpBase.to_json())

# convert the object into a dict
routing_protocol_customer_route_ip_base_dict = routing_protocol_customer_route_ip_base_instance.to_dict()
# create an instance of RoutingProtocolCustomerRouteIpBase from a dict
routing_protocol_customer_route_ip_base_from_dict = RoutingProtocolCustomerRouteIpBase.from_dict(routing_protocol_customer_route_ip_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


