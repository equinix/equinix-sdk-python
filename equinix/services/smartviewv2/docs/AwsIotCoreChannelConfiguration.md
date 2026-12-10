# AwsIotCoreChannelConfiguration

The configuration for an 'AWS_IOT_CORE' channel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 

## Example

```python
from equinix.services.smartviewv2.models.aws_iot_core_channel_configuration import AwsIotCoreChannelConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of AwsIotCoreChannelConfiguration from a JSON string
aws_iot_core_channel_configuration_instance = AwsIotCoreChannelConfiguration.from_json(json)
# print the JSON string representation of the object
print(AwsIotCoreChannelConfiguration.to_json())

# convert the object into a dict
aws_iot_core_channel_configuration_dict = aws_iot_core_channel_configuration_instance.to_dict()
# create an instance of AwsIotCoreChannelConfiguration from a dict
aws_iot_core_channel_configuration_from_dict = AwsIotCoreChannelConfiguration.from_dict(aws_iot_core_channel_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


