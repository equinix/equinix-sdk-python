# Channel

Subscription can be created using one channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_type** | [**ChannelChannelType**](ChannelChannelType.md) |  | [optional] 
**aws_iot_core_channel_configuration** | [**AwsIotCoreChannelConfiguration**](AwsIotCoreChannelConfiguration.md) |  | [optional] 
**webhook_channel_configuration** | [**WebhookChannelConfiguration**](WebhookChannelConfiguration.md) |  | [optional] 
**azure_channel_configuration** | [**AzureChannelConfiguration**](AzureChannelConfiguration.md) |  | [optional] 
**rest_channel_configuration** | **object** | The configuration for a &#39;REST&#39; channel. No parameters are required; send an empty object. Use the subscription ID returned in the &#x60;Location&#x60; header to consume the real-time feed from the Equinix API. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.channel import Channel

# TODO update the JSON string below
json = "{}"
# create an instance of Channel from a JSON string
channel_instance = Channel.from_json(json)
# print the JSON string representation of the object
print(Channel.to_json())

# convert the object into a dict
channel_dict = channel_instance.to_dict()
# create an instance of Channel from a dict
channel_from_dict = Channel.from_dict(channel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


