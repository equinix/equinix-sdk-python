# VirtualBandwidthConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_case** | [**GetRoutingConfigurationsUseCaseParameter**](GetRoutingConfigurationsUseCaseParameter.md) |  | 
**billing** | [**VirtualBandwidthConfigurationBilling**](VirtualBandwidthConfigurationBilling.md) |  | 
**bandwidth** | **int** | in Mbps | 
**min_bandwidth_commit** | **int** | in Mbps | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_bandwidth_configuration import VirtualBandwidthConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualBandwidthConfiguration from a JSON string
virtual_bandwidth_configuration_instance = VirtualBandwidthConfiguration.from_json(json)
# print the JSON string representation of the object
print(VirtualBandwidthConfiguration.to_json())

# convert the object into a dict
virtual_bandwidth_configuration_dict = virtual_bandwidth_configuration_instance.to_dict()
# create an instance of VirtualBandwidthConfiguration from a dict
virtual_bandwidth_configuration_from_dict = VirtualBandwidthConfiguration.from_dict(virtual_bandwidth_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


