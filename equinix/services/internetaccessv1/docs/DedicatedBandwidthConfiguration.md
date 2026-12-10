# DedicatedBandwidthConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**use_case** | [**GetRoutingConfigurationsUseCaseParameter**](GetRoutingConfigurationsUseCaseParameter.md) |  | 
**bandwidth** | **int** | in Mbps | 
**min_bandwidth_commit** | **int** | in Mbps | [optional] 
**billing** | [**GetDedicatedBandwidthConfigurationsBillingParameter**](GetDedicatedBandwidthConfigurationsBillingParameter.md) |  | [optional] 
**connection** | [**DedicatedBandwidthConfigurationConnection**](DedicatedBandwidthConfigurationConnection.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_bandwidth_configuration import DedicatedBandwidthConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedBandwidthConfiguration from a JSON string
dedicated_bandwidth_configuration_instance = DedicatedBandwidthConfiguration.from_json(json)
# print the JSON string representation of the object
print(DedicatedBandwidthConfiguration.to_json())

# convert the object into a dict
dedicated_bandwidth_configuration_dict = dedicated_bandwidth_configuration_instance.to_dict()
# create an instance of DedicatedBandwidthConfiguration from a dict
dedicated_bandwidth_configuration_from_dict = DedicatedBandwidthConfiguration.from_dict(dedicated_bandwidth_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


