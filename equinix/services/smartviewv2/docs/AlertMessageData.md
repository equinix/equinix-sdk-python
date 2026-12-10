# AlertMessageData

alert message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | message type | [default to 'custom-alert']
**data** | [**Alert**](Alert.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.alert_message_data import AlertMessageData

# TODO update the JSON string below
json = "{}"
# create an instance of AlertMessageData from a JSON string
alert_message_data_instance = AlertMessageData.from_json(json)
# print the JSON string representation of the object
print(AlertMessageData.to_json())

# convert the object into a dict
alert_message_data_dict = alert_message_data_instance.to_dict()
# create an instance of AlertMessageData from a dict
alert_message_data_from_dict = AlertMessageData.from_dict(alert_message_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


