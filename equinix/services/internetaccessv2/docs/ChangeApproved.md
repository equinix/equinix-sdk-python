# ChangeApproved


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** |  | [default to 'APPROVED']
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeData**](ChangeData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_approved import ChangeApproved

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeApproved from a JSON string
change_approved_instance = ChangeApproved.from_json(json)
# print the JSON string representation of the object
print(ChangeApproved.to_json())

# convert the object into a dict
change_approved_dict = change_approved_instance.to_dict()
# create an instance of ChangeApproved from a dict
change_approved_from_dict = ChangeApproved.from_dict(change_approved_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


