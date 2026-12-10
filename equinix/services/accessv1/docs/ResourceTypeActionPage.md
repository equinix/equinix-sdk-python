# ResourceTypeActionPage

A paginated list of resource type actions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[ResourceTypeAction]**](ResourceTypeAction.md) | A list of resource type actions. | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.resource_type_action_page import ResourceTypeActionPage

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceTypeActionPage from a JSON string
resource_type_action_page_instance = ResourceTypeActionPage.from_json(json)
# print the JSON string representation of the object
print(ResourceTypeActionPage.to_json())

# convert the object into a dict
resource_type_action_page_dict = resource_type_action_page_instance.to_dict()
# create an instance of ResourceTypeActionPage from a dict
resource_type_action_page_from_dict = ResourceTypeActionPage.from_dict(resource_type_action_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


