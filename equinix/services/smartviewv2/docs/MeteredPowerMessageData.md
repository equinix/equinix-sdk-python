# MeteredPowerMessageData

metered-power message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | message type | [default to 'metered-power']
**data** | [**MeteredPower**](MeteredPower.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.metered_power_message_data import MeteredPowerMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of MeteredPowerMessageData from a JSON string
metered_power_message_data_instance = MeteredPowerMessageData.from_json(json)
# print the JSON string representation of the object
print(MeteredPowerMessageData.to_json())

# convert the object into a dict
metered_power_message_data_dict = metered_power_message_data_instance.to_dict()
# create an instance of MeteredPowerMessageData from a dict
metered_power_message_data_from_dict = MeteredPowerMessageData.from_dict(metered_power_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


