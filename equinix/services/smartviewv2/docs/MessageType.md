# MessageType

Message type for a given subscription

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asset** | [**List[Asset]**](Asset.md) | List of asset message type to subscribe | [optional] 
**environmental** | [**List[Environmental]**](Environmental.md) | List of environmental message type to subscribe | [optional] 
**power** | [**List[PowerMessage]**](PowerMessage.md) | List of power message type to subscribe | [optional] 
**metered_power** | [**List[MeteredPower]**](MeteredPower.md) | List of metered power message type to subscribe | [optional] 
**system_alert** | [**List[SystemAlert]**](SystemAlert.md) | List of system alert message type to subscribe | [optional] 
**custom_alert** | [**List[CustomAlert]**](CustomAlert.md) | List of custom alert message type to subscribe | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.message_type import MessageType

# TODO update the JSON string below
json = "{}"
# create an instance of MessageType from a JSON string
message_type_instance = MessageType.from_json(json)
# print the JSON string representation of the object
print(MessageType.to_json())

# convert the object into a dict
message_type_dict = message_type_instance.to_dict()
# create an instance of MessageType from a dict
message_type_from_dict = MessageType.from_dict(message_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


