# VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | [**ProductCatalogImportPolicy**](ProductCatalogImportPolicy.md) |  | 
**prefix_length** | **int** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_routing_protocol_ip_customer_route import VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute from a JSON string
virtual_connection_default_configuration_routing_protocol_ip_customer_route_instance = VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute.to_json())

# convert the object into a dict
virtual_connection_default_configuration_routing_protocol_ip_customer_route_dict = virtual_connection_default_configuration_routing_protocol_ip_customer_route_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute from a dict
virtual_connection_default_configuration_routing_protocol_ip_customer_route_from_dict = VirtualConnectionDefaultConfigurationRoutingProtocolIpCustomerRoute.from_dict(virtual_connection_default_configuration_routing_protocol_ip_customer_route_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


