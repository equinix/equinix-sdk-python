# ChangeRequested


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** |  | [default to 'REQUESTED']
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeData**](ChangeData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_requested import ChangeRequested

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeRequested from a JSON string
change_requested_instance = ChangeRequested.from_json(json)
# print the JSON string representation of the object
print(ChangeRequested.to_json())

# convert the object into a dict
change_requested_dict = change_requested_instance.to_dict()
# create an instance of ChangeRequested from a dict
change_requested_from_dict = ChangeRequested.from_dict(change_requested_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


