# CustomAlert

Custom Alert messages are sent when user-defined alert conditions become true. The message contains the data point value that triggered the alert.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** |  | 
**ibx** | **List[str]** |  | 
**user** | **str** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.custom_alert import CustomAlert

# TODO update the JSON string below
json = "{}"
# create an instance of CustomAlert from a JSON string
custom_alert_instance = CustomAlert.from_json(json)
# print the JSON string representation of the object
print(CustomAlert.to_json())

# convert the object into a dict
custom_alert_dict = custom_alert_instance.to_dict()
# create an instance of CustomAlert from a dict
custom_alert_from_dict = CustomAlert.from_dict(custom_alert_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


