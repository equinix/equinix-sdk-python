# ChangeRejected


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** |  | [default to 'REJECTED']
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeRejectedData**](ChangeRejectedData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_rejected import ChangeRejected

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeRejected from a JSON string
change_rejected_instance = ChangeRejected.from_json(json)
# print the JSON string representation of the object
print(ChangeRejected.to_json())

# convert the object into a dict
change_rejected_dict = change_rejected_instance.to_dict()
# create an instance of ChangeRejected from a dict
change_rejected_from_dict = ChangeRejected.from_dict(change_rejected_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


