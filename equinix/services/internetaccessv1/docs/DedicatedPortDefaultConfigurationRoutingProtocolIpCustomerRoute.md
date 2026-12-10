# DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | [**RoutingProtocolConfigurationIpCustomerRouteImportPolicy**](RoutingProtocolConfigurationIpCustomerRouteImportPolicy.md) |  | [optional] 
**prefix_length** | **int** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration_routing_protocol_ip_customer_route import DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute from a JSON string
dedicated_port_default_configuration_routing_protocol_ip_customer_route_instance = DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute.to_json())

# convert the object into a dict
dedicated_port_default_configuration_routing_protocol_ip_customer_route_dict = dedicated_port_default_configuration_routing_protocol_ip_customer_route_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute from a dict
dedicated_port_default_configuration_routing_protocol_ip_customer_route_from_dict = DedicatedPortDefaultConfigurationRoutingProtocolIpCustomerRoute.from_dict(dedicated_port_default_configuration_routing_protocol_ip_customer_route_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


