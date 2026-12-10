# RoleAssignmentAssignmentScopeParent

When assignmentScope type is PORT, this must be the owning project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Id the project that owns this port | 
**type** | [**CreateRoleAssignmentInputAssignmentScopeParentType**](CreateRoleAssignmentInputAssignmentScopeParentType.md) |  | 
**name** | **str** | Name of object refered to by assignmentScope id | [optional] 

## Example

```python
from equinix.services.accessv1.models.role_assignment_assignment_scope_parent import RoleAssignmentAssignmentScopeParent

# TODO update the JSON string below
json = "{}"
# create an instance of RoleAssignmentAssignmentScopeParent from a JSON string
role_assignment_assignment_scope_parent_instance = RoleAssignmentAssignmentScopeParent.from_json(json)
# print the JSON string representation of the object
print(RoleAssignmentAssignmentScopeParent.to_json())

# convert the object into a dict
role_assignment_assignment_scope_parent_dict = role_assignment_assignment_scope_parent_instance.to_dict()
# create an instance of RoleAssignmentAssignmentScopeParent from a dict
role_assignment_assignment_scope_parent_from_dict = RoleAssignmentAssignmentScopeParent.from_dict(role_assignment_assignment_scope_parent_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


