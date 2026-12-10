# WebhookChannelConfiguration

The configuration for a 'WEBHOOK' channel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ssl_certificate** | **str** |  | [optional] 
**url** | **str** |  | 
**number_of_retries** | **int** |  | [optional] 
**number_of_concurrent_calls** | **int** |  | [optional] 
**batch_size** | **int** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.webhook_channel_configuration import WebhookChannelConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookChannelConfiguration from a JSON string
webhook_channel_configuration_instance = WebhookChannelConfiguration.from_json(json)
# print the JSON string representation of the object
print(WebhookChannelConfiguration.to_json())

# convert the object into a dict
webhook_channel_configuration_dict = webhook_channel_configuration_instance.to_dict()
# create an instance of WebhookChannelConfiguration from a dict
webhook_channel_configuration_from_dict = WebhookChannelConfiguration.from_dict(webhook_channel_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


