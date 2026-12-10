# RoutingProtocolConfigurationIpCustomerRoute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**import_policy** | [**RoutingProtocolConfigurationIpCustomerRouteImportPolicy**](RoutingProtocolConfigurationIpCustomerRouteImportPolicy.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration_ip_customer_route import RoutingProtocolConfigurationIpCustomerRoute

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfigurationIpCustomerRoute from a JSON string
routing_protocol_configuration_ip_customer_route_instance = RoutingProtocolConfigurationIpCustomerRoute.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfigurationIpCustomerRoute.to_json())

# convert the object into a dict
routing_protocol_configuration_ip_customer_route_dict = routing_protocol_configuration_ip_customer_route_instance.to_dict()
# create an instance of RoutingProtocolConfigurationIpCustomerRoute from a dict
routing_protocol_configuration_ip_customer_route_from_dict = RoutingProtocolConfigurationIpCustomerRoute.from_dict(routing_protocol_configuration_ip_customer_route_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


