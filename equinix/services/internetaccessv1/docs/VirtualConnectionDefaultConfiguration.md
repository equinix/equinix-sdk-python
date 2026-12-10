# VirtualConnectionDefaultConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ProductCatalogRedundancy**](ProductCatalogRedundancy.md) |  | 
**use_case** | [**ProductCatalogUseCase**](ProductCatalogUseCase.md) |  | 
**billing** | [**ProductCatalogBillingType**](ProductCatalogBillingType.md) |  | 
**bandwidth** | **int** | in Mbps | 
**min_bandwidth_commit** | **int** | in Mbps | [optional] 
**connection** | [**VirtualConnectionDefaultConfigurationConnection**](VirtualConnectionDefaultConfigurationConnection.md) |  | 
**routing_protocol** | [**VirtualConnectionDefaultConfigurationRoutingProtocol**](VirtualConnectionDefaultConfigurationRoutingProtocol.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration import VirtualConnectionDefaultConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfiguration from a JSON string
virtual_connection_default_configuration_instance = VirtualConnectionDefaultConfiguration.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfiguration.to_json())

# convert the object into a dict
virtual_connection_default_configuration_dict = virtual_connection_default_configuration_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfiguration from a dict
virtual_connection_default_configuration_from_dict = VirtualConnectionDefaultConfiguration.from_dict(virtual_connection_default_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


