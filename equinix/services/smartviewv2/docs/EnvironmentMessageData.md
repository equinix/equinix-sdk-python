# EnvironmentMessageData

environment message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | message type | [default to 'environmental']
**data** | [**Environment**](Environment.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.environment_message_data import EnvironmentMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of EnvironmentMessageData from a JSON string
environment_message_data_instance = EnvironmentMessageData.from_json(json)
# print the JSON string representation of the object
print(EnvironmentMessageData.to_json())

# convert the object into a dict
environment_message_data_dict = environment_message_data_instance.to_dict()
# create an instance of EnvironmentMessageData from a dict
environment_message_data_from_dict = EnvironmentMessageData.from_dict(environment_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


