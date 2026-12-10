# ChangeCompleted


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** |  | [default to 'COMPLETED']
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeData**](ChangeData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_completed import ChangeCompleted

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeCompleted from a JSON string
change_completed_instance = ChangeCompleted.from_json(json)
# print the JSON string representation of the object
print(ChangeCompleted.to_json())

# convert the object into a dict
change_completed_dict = change_completed_instance.to_dict()
# create an instance of ChangeCompleted from a dict
change_completed_from_dict = ChangeCompleted.from_dict(change_completed_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


