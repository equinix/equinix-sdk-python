# CustomerRouteConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ProductCatalogRedundancy**](ProductCatalogRedundancy.md) |  | [optional] 
**use_case** | [**GetRoutingConfigurationsUseCaseParameter**](GetRoutingConfigurationsUseCaseParameter.md) |  | [optional] 
**routing_protocol** | [**CustomerRouteConfigurationRoutingProtocol**](CustomerRouteConfigurationRoutingProtocol.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route_configuration import CustomerRouteConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRouteConfiguration from a JSON string
customer_route_configuration_instance = CustomerRouteConfiguration.from_json(json)
# print the JSON string representation of the object
print(CustomerRouteConfiguration.to_json())

# convert the object into a dict
customer_route_configuration_dict = customer_route_configuration_instance.to_dict()
# create an instance of CustomerRouteConfiguration from a dict
customer_route_configuration_from_dict = CustomerRouteConfiguration.from_dict(customer_route_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


