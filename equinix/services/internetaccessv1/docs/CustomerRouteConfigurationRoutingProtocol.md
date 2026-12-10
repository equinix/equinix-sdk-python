# CustomerRouteConfigurationRoutingProtocol

One of properties ipv4 and ipv6 will be always present in routing protocol object.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**CustomerRouteConfigurationRoutingProtocolType**](CustomerRouteConfigurationRoutingProtocolType.md) |  | 
**ipv4** | [**CustomerRouteConfigurationRoutingProtocolIp**](CustomerRouteConfigurationRoutingProtocolIp.md) |  | [optional] 
**ipv6** | [**CustomerRouteConfigurationRoutingProtocolIp**](CustomerRouteConfigurationRoutingProtocolIp.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route_configuration_routing_protocol import CustomerRouteConfigurationRoutingProtocol

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRouteConfigurationRoutingProtocol from a JSON string
customer_route_configuration_routing_protocol_instance = CustomerRouteConfigurationRoutingProtocol.from_json(json)
# print the JSON string representation of the object
print(CustomerRouteConfigurationRoutingProtocol.to_json())

# convert the object into a dict
customer_route_configuration_routing_protocol_dict = customer_route_configuration_routing_protocol_instance.to_dict()
# create an instance of CustomerRouteConfigurationRoutingProtocol from a dict
customer_route_configuration_routing_protocol_from_dict = CustomerRouteConfigurationRoutingProtocol.from_dict(customer_route_configuration_routing_protocol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


