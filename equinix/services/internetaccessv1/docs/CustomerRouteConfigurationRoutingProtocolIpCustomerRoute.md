# CustomerRouteConfigurationRoutingProtocolIpCustomerRoute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | [**RoutingProtocolConfigurationIpCustomerRouteImportPolicy**](RoutingProtocolConfigurationIpCustomerRouteImportPolicy.md) |  | [optional] 
**prefix_length** | **int** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route_configuration_routing_protocol_ip_customer_route import CustomerRouteConfigurationRoutingProtocolIpCustomerRoute

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRouteConfigurationRoutingProtocolIpCustomerRoute from a JSON string
customer_route_configuration_routing_protocol_ip_customer_route_instance = CustomerRouteConfigurationRoutingProtocolIpCustomerRoute.from_json(json)
# print the JSON string representation of the object
print(CustomerRouteConfigurationRoutingProtocolIpCustomerRoute.to_json())

# convert the object into a dict
customer_route_configuration_routing_protocol_ip_customer_route_dict = customer_route_configuration_routing_protocol_ip_customer_route_instance.to_dict()
# create an instance of CustomerRouteConfigurationRoutingProtocolIpCustomerRoute from a dict
customer_route_configuration_routing_protocol_ip_customer_route_from_dict = CustomerRouteConfigurationRoutingProtocolIpCustomerRoute.from_dict(customer_route_configuration_routing_protocol_ip_customer_route_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


