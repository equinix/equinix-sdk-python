# PowerMessage

Power messages provide the latest power usage data at the circuit-level.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** |  | 
**ibx** | **List[str]** |  | 

## Example

```python
from equinix.services.smartviewv2.models.power_message import PowerMessage

# TODO update the JSON string below
json = "{}"
# create an instance of PowerMessage from a JSON string
power_message_instance = PowerMessage.from_json(json)
# print the JSON string representation of the object
print(PowerMessage.to_json())

# convert the object into a dict
power_message_dict = power_message_instance.to_dict()
# create an instance of PowerMessage from a dict
power_message_from_dict = PowerMessage.from_dict(power_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


