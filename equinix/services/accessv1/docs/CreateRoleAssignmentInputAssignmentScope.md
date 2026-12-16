# CreateRoleAssignmentInputAssignmentScope

The scope this assignment applies to, usually a specific Project or Organization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**type** | **str** | Type of object refered to by assignmentScope id; must be one of the types allowed by the Role | 
**parent** | [**CreateRoleAssignmentInputAssignmentScopeParent**](CreateRoleAssignmentInputAssignmentScopeParent.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.create_role_assignment_input_assignment_scope import CreateRoleAssignmentInputAssignmentScope

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRoleAssignmentInputAssignmentScope from a JSON string
create_role_assignment_input_assignment_scope_instance = CreateRoleAssignmentInputAssignmentScope.from_json(json)
# print the JSON string representation of the object
print(CreateRoleAssignmentInputAssignmentScope.to_json())

# convert the object into a dict
create_role_assignment_input_assignment_scope_dict = create_role_assignment_input_assignment_scope_instance.to_dict()
# create an instance of CreateRoleAssignmentInputAssignmentScope from a dict
create_role_assignment_input_assignment_scope_from_dict = CreateRoleAssignmentInputAssignmentScope.from_dict(create_role_assignment_input_assignment_scope_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


