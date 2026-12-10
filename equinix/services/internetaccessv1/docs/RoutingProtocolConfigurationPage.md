# RoutingProtocolConfigurationPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[RoutingProtocolConfiguration]**](RoutingProtocolConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.routing_protocol_configuration_page import RoutingProtocolConfigurationPage

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingProtocolConfigurationPage from a JSON string
routing_protocol_configuration_page_instance = RoutingProtocolConfigurationPage.from_json(json)
# print the JSON string representation of the object
print(RoutingProtocolConfigurationPage.to_json())

# convert the object into a dict
routing_protocol_configuration_page_dict = routing_protocol_configuration_page_instance.to_dict()
# create an instance of RoutingProtocolConfigurationPage from a dict
routing_protocol_configuration_page_from_dict = RoutingProtocolConfigurationPage.from_dict(routing_protocol_configuration_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


