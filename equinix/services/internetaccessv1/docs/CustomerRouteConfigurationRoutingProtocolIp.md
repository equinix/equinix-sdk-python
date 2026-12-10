# CustomerRouteConfigurationRoutingProtocolIp


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_route** | [**CustomerRouteConfigurationRoutingProtocolIpCustomerRoute**](CustomerRouteConfigurationRoutingProtocolIpCustomerRoute.md) |  | [optional] 
**peering** | [**CustomerRouteConfigurationRoutingProtocolIpPeering**](CustomerRouteConfigurationRoutingProtocolIpPeering.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route_configuration_routing_protocol_ip import CustomerRouteConfigurationRoutingProtocolIp

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRouteConfigurationRoutingProtocolIp from a JSON string
customer_route_configuration_routing_protocol_ip_instance = CustomerRouteConfigurationRoutingProtocolIp.from_json(json)
# print the JSON string representation of the object
print(CustomerRouteConfigurationRoutingProtocolIp.to_json())

# convert the object into a dict
customer_route_configuration_routing_protocol_ip_dict = customer_route_configuration_routing_protocol_ip_instance.to_dict()
# create an instance of CustomerRouteConfigurationRoutingProtocolIp from a dict
customer_route_configuration_routing_protocol_ip_from_dict = CustomerRouteConfigurationRoutingProtocolIp.from_dict(customer_route_configuration_routing_protocol_ip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


