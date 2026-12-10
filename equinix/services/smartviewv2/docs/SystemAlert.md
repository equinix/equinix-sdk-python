# SystemAlert

System Alert messages are sent when Equinix-defined alert conditions become true. The message contains the data point value that triggered the alert as well as the current value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** |  | 
**ibx** | **List[str]** |  | 

## Example

```python
from equinix.services.smartviewv2.models.system_alert import SystemAlert

# TODO update the JSON string below
json = "{}"
# create an instance of SystemAlert from a JSON string
system_alert_instance = SystemAlert.from_json(json)
# print the JSON string representation of the object
print(SystemAlert.to_json())

# convert the object into a dict
system_alert_dict = system_alert_instance.to_dict()
# create an instance of SystemAlert from a dict
system_alert_from_dict = SystemAlert.from_dict(system_alert_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


