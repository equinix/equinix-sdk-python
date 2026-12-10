# ChangeSubmittedForApproval


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** |  | [default to 'SUBMITTED_FOR_APPROVAL']
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeData**](ChangeData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_submitted_for_approval import ChangeSubmittedForApproval

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeSubmittedForApproval from a JSON string
change_submitted_for_approval_instance = ChangeSubmittedForApproval.from_json(json)
# print the JSON string representation of the object
print(ChangeSubmittedForApproval.to_json())

# convert the object into a dict
change_submitted_for_approval_dict = change_submitted_for_approval_instance.to_dict()
# create an instance of ChangeSubmittedForApproval from a dict
change_submitted_for_approval_from_dict = ChangeSubmittedForApproval.from_dict(change_submitted_for_approval_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


