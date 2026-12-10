# RoleList

A paginated list of roles.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[RoleDetails]**](RoleDetails.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.role_list import RoleList

# TODO update the JSON string below
json = "{}"
# create an instance of RoleList from a JSON string
role_list_instance = RoleList.from_json(json)
# print the JSON string representation of the object
print(RoleList.to_json())

# convert the object into a dict
role_list_dict = role_list_instance.to_dict()
# create an instance of RoleList from a dict
role_list_from_dict = RoleList.from_dict(role_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


