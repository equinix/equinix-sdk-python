# DedicatedPortDefaultConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ProductCatalogRedundancy**](ProductCatalogRedundancy.md) |  | [optional] 
**use_case** | [**GetRoutingConfigurationsUseCaseParameter**](GetRoutingConfigurationsUseCaseParameter.md) |  | [optional] 
**billing** | [**VirtualBandwidthConfigurationBilling**](VirtualBandwidthConfigurationBilling.md) |  | 
**bandwidth** | **int** | in Mbps | [optional] 
**min_bandwidth_commit** | **int** | in Mbps | [optional] 
**connection** | [**DedicatedPortDefaultConfigurationConnection**](DedicatedPortDefaultConfigurationConnection.md) |  | 
**routing_protocol** | [**DedicatedPortDefaultConfigurationRoutingProtocol**](DedicatedPortDefaultConfigurationRoutingProtocol.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configuration import DedicatedPortDefaultConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfiguration from a JSON string
dedicated_port_default_configuration_instance = DedicatedPortDefaultConfiguration.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfiguration.to_json())

# convert the object into a dict
dedicated_port_default_configuration_dict = dedicated_port_default_configuration_instance.to_dict()
# create an instance of DedicatedPortDefaultConfiguration from a dict
dedicated_port_default_configuration_from_dict = DedicatedPortDefaultConfiguration.from_dict(dedicated_port_default_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


