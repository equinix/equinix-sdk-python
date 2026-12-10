# ResourceTypeList

A paginated list of resource types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[ResourceType]**](ResourceType.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.resource_type_list import ResourceTypeList

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceTypeList from a JSON string
resource_type_list_instance = ResourceTypeList.from_json(json)
# print the JSON string representation of the object
print(ResourceTypeList.to_json())

# convert the object into a dict
resource_type_list_dict = resource_type_list_instance.to_dict()
# create an instance of ResourceTypeList from a dict
resource_type_list_from_dict = ResourceTypeList.from_dict(resource_type_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


