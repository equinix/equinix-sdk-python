# RoleAssignmentAssignmentScope

The scope this assignment applies to, usually a specific Project or Organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | **str** | Type of object that defines the scope of a role assignment (e.g. PROJECT, ORGANIZATION). | 
**name** | **str** | Name of object refered to by assignmentScope id | [optional] 
**parent** | [**RoleAssignmentAssignmentScopeParent**](RoleAssignmentAssignmentScopeParent.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.role_assignment_assignment_scope import RoleAssignmentAssignmentScope

# TODO update the JSON string below
json = "{}"
# create an instance of RoleAssignmentAssignmentScope from a JSON string
role_assignment_assignment_scope_instance = RoleAssignmentAssignmentScope.from_json(json)
# print the JSON string representation of the object
print(RoleAssignmentAssignmentScope.to_json())

# convert the object into a dict
role_assignment_assignment_scope_dict = role_assignment_assignment_scope_instance.to_dict()
# create an instance of RoleAssignmentAssignmentScope from a dict
role_assignment_assignment_scope_from_dict = RoleAssignmentAssignmentScope.from_dict(role_assignment_assignment_scope_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


