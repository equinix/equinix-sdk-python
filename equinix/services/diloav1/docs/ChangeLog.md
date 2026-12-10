# ChangeLog

Change interface

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_date_time** | **datetime** | Date and time of Digital LOA document creation. | [optional] 

## Example

```python
from equinix.services.diloav1.models.change_log import ChangeLog

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeLog from a JSON string
change_log_instance = ChangeLog.from_json(json)
# print the JSON string representation of the object
print(ChangeLog.to_json())

# convert the object into a dict
change_log_dict = change_log_instance.to_dict()
# create an instance of ChangeLog from a dict
change_log_from_dict = ChangeLog.from_dict(change_log_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


