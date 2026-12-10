# CreateRoleAssignmentInputAssignmentScopeParent

When assignmentScope type is PORT, the owning project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Id the project that owns this port | 
**type** | [**CreateRoleAssignmentInputAssignmentScopeParentType**](CreateRoleAssignmentInputAssignmentScopeParentType.md) |  | 

## Example

```python
from equinix.services.accessv1.models.create_role_assignment_input_assignment_scope_parent import CreateRoleAssignmentInputAssignmentScopeParent

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRoleAssignmentInputAssignmentScopeParent from a JSON string
create_role_assignment_input_assignment_scope_parent_instance = CreateRoleAssignmentInputAssignmentScopeParent.from_json(json)
# print the JSON string representation of the object
print(CreateRoleAssignmentInputAssignmentScopeParent.to_json())

# convert the object into a dict
create_role_assignment_input_assignment_scope_parent_dict = create_role_assignment_input_assignment_scope_parent_instance.to_dict()
# create an instance of CreateRoleAssignmentInputAssignmentScopeParent from a dict
create_role_assignment_input_assignment_scope_parent_from_dict = CreateRoleAssignmentInputAssignmentScopeParent.from_dict(create_role_assignment_input_assignment_scope_parent_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


