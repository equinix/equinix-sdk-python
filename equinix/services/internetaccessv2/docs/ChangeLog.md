# ChangeLog


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_by** | **str** | Account number of the account used for object creation | 
**created_by_full_name** | **str** | Full name of the account used for object creation | 
**created_by_email** | **str** | E-mail of the account used for object creation | 
**created_date_time** | **datetime** | Date and time of object creation | 
**updated_by** | **str** | Account number of the account that updated the object last time | 
**updated_by_full_name** | **str** | Full name of the account that updated the object last time | 
**updated_by_email** | **str** | E-mail of the account that updated the object last time | 
**updated_date_time** | **datetime** | Date and time of the account that updated the object last time | 
**deleted_by** | **str** | Account number of the account that updated the object last time | [optional] 
**deleted_by_full_name** | **str** | Full name of the account that updated the object last time | [optional] 
**deleted_by_email** | **str** | E-mail of the account that updated the object last time | [optional] 
**deleted_date_time** | **datetime** | Date and time of the account that updated the object last time | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.change_log import ChangeLog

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


