# ChangeBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** | Current outcome of the change flow. Allowed values: - REQUESTED - SUBMITTED_FOR_APPROVAL - APPROVED - REJECTED - COMPLETED - FAILED  | 
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeData**](ChangeData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_base import ChangeBase

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeBase from a JSON string
change_base_instance = ChangeBase.from_json(json)
# print the JSON string representation of the object
print(ChangeBase.to_json())

# convert the object into a dict
change_base_dict = change_base_instance.to_dict()
# create an instance of ChangeBase from a dict
change_base_from_dict = ChangeBase.from_dict(change_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


