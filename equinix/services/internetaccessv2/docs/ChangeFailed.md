# ChangeFailed


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | Uniquely identifies a change | 
**type** | [**ChangeType**](ChangeType.md) |  | 
**status** | **str** |  | [default to 'FAILED']
**created_date_time** | **datetime** | Set when change flow starts | 
**updated_date_time** | **datetime** | Set when change object is updated | [optional] 
**information** | **str** | Additional information | [optional] 
**data** | [**ChangeFailedData**](ChangeFailedData.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.change_failed import ChangeFailed

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeFailed from a JSON string
change_failed_instance = ChangeFailed.from_json(json)
# print the JSON string representation of the object
print(ChangeFailed.to_json())

# convert the object into a dict
change_failed_dict = change_failed_instance.to_dict()
# create an instance of ChangeFailed from a dict
change_failed_from_dict = ChangeFailed.from_dict(change_failed_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


