# RoleAssignmentList

A paginated list of role assignments.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[RoleAssignment]**](RoleAssignment.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.role_assignment_list import RoleAssignmentList

# TODO update the JSON string below
json = "{}"
# create an instance of RoleAssignmentList from a JSON string
role_assignment_list_instance = RoleAssignmentList.from_json(json)
# print the JSON string representation of the object
print(RoleAssignmentList.to_json())

# convert the object into a dict
role_assignment_list_dict = role_assignment_list_instance.to_dict()
# create an instance of RoleAssignmentList from a dict
role_assignment_list_from_dict = RoleAssignmentList.from_dict(role_assignment_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


