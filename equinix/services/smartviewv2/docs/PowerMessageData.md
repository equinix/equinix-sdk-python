# PowerMessageData

power message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | message type | [default to 'power']
**data** | [**Power**](Power.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.power_message_data import PowerMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of PowerMessageData from a JSON string
power_message_data_instance = PowerMessageData.from_json(json)
# print the JSON string representation of the object
print(PowerMessageData.to_json())

# convert the object into a dict
power_message_data_dict = power_message_data_instance.to_dict()
# create an instance of PowerMessageData from a dict
power_message_data_from_dict = PowerMessageData.from_dict(power_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


