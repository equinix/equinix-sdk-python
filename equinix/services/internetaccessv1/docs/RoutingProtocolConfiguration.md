# RoutingProtocolConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_case** | [**GetRoutingConfigurationsUseCaseParameter**](GetRoutingConfigurationsUseCaseParameter.md) |  | 
**type** | [**ProductCatalogRedundancy**](ProductCatalogRedundancy.md) |  | 
**routing_protocol** | [**RoutingProtocolConfigurationRoutingProtocol**](RoutingProtocolConfigurationRoutingProtocol.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration import RoutingProtocolConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfiguration from a JSON string
routing_protocol_configuration_instance = RoutingProtocolConfiguration.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfiguration.to_json())

# convert the object into a dict
routing_protocol_configuration_dict = routing_protocol_configuration_instance.to_dict()
# create an instance of RoutingProtocolConfiguration from a dict
routing_protocol_configuration_from_dict = RoutingProtocolConfiguration.from_dict(routing_protocol_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


