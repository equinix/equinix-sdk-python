# DedicatedBandwidthConfigurationConnection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aside** | [**DedicatedBandwidthConfigurationConnectionAside**](DedicatedBandwidthConfigurationConnectionAside.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_bandwidth_configuration_connection import DedicatedBandwidthConfigurationConnection

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedBandwidthConfigurationConnection from a JSON string
dedicated_bandwidth_configuration_connection_instance = DedicatedBandwidthConfigurationConnection.from_json(json)
# print the JSON string representation of the object
print(DedicatedBandwidthConfigurationConnection.to_json())

# convert the object into a dict
dedicated_bandwidth_configuration_connection_dict = dedicated_bandwidth_configuration_connection_instance.to_dict()
# create an instance of DedicatedBandwidthConfigurationConnection from a dict
dedicated_bandwidth_configuration_connection_from_dict = DedicatedBandwidthConfigurationConnection.from_dict(dedicated_bandwidth_configuration_connection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


