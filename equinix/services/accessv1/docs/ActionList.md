# ActionList

A paginated list of actions available on a service.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[ListedAction]**](ListedAction.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.action_list import ActionList

# TODO update the JSON string below
json = "{}"
# create an instance of ActionList from a JSON string
action_list_instance = ActionList.from_json(json)
# print the JSON string representation of the object
print(ActionList.to_json())

# convert the object into a dict
action_list_dict = action_list_instance.to_dict()
# create an instance of ActionList from a dict
action_list_from_dict = ActionList.from_dict(action_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


