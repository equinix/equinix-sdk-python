# DedicatedBandwidthConfigurationConnectionAside


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_point** | [**DedicatedBandwidthConfigurationConnectionAsideAccessPoint**](DedicatedBandwidthConfigurationConnectionAsideAccessPoint.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_bandwidth_configuration_connection_aside import DedicatedBandwidthConfigurationConnectionAside

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedBandwidthConfigurationConnectionAside from a JSON string
dedicated_bandwidth_configuration_connection_aside_instance = DedicatedBandwidthConfigurationConnectionAside.from_json(json)
# print the JSON string representation of the object
print(DedicatedBandwidthConfigurationConnectionAside.to_json())

# convert the object into a dict
dedicated_bandwidth_configuration_connection_aside_dict = dedicated_bandwidth_configuration_connection_aside_instance.to_dict()
# create an instance of DedicatedBandwidthConfigurationConnectionAside from a dict
dedicated_bandwidth_configuration_connection_aside_from_dict = DedicatedBandwidthConfigurationConnectionAside.from_dict(dedicated_bandwidth_configuration_connection_aside_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


