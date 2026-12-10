# AzureChannelConfiguration

The configuration for an 'AZURE' channel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number_of_retries** | **int** |  | [optional] 
**number_of_concurrent_calls** | **int** |  | [optional] 
**batch_size** | **int** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.azure_channel_configuration import AzureChannelConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of AzureChannelConfiguration from a JSON string
azure_channel_configuration_instance = AzureChannelConfiguration.from_json(json)
# print the JSON string representation of the object
print(AzureChannelConfiguration.to_json())

# convert the object into a dict
azure_channel_configuration_dict = azure_channel_configuration_instance.to_dict()
# create an instance of AzureChannelConfiguration from a dict
azure_channel_configuration_from_dict = AzureChannelConfiguration.from_dict(azure_channel_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


