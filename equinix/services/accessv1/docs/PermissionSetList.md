# PermissionSetList

A paginated list of permission sets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[PermissionSet]**](PermissionSet.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.permission_set_list import PermissionSetList

# TODO update the JSON string below
json = "{}"
# create an instance of PermissionSetList from a JSON string
permission_set_list_instance = PermissionSetList.from_json(json)
# print the JSON string representation of the object
print(PermissionSetList.to_json())

# convert the object into a dict
permission_set_list_dict = permission_set_list_instance.to_dict()
# create an instance of PermissionSetList from a dict
permission_set_list_from_dict = PermissionSetList.from_dict(permission_set_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


