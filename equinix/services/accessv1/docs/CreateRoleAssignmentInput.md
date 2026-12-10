# CreateRoleAssignmentInput

Input for creating a role assignment, associating a principal with a role in a given scope.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**principal** | **str** | Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. | 
**role_id** | **str** | Uniquely identifies an access policy within a project. | 
**assignment_scope** | [**CreateRoleAssignmentInputAssignmentScope**](CreateRoleAssignmentInputAssignmentScope.md) |  | 

## Example

```python
from equinix.services.accessv1.models.create_role_assignment_input import CreateRoleAssignmentInput

# TODO update the JSON string below
json = "{}"
# create an instance of CreateRoleAssignmentInput from a JSON string
create_role_assignment_input_instance = CreateRoleAssignmentInput.from_json(json)
# print the JSON string representation of the object
print(CreateRoleAssignmentInput.to_json())

# convert the object into a dict
create_role_assignment_input_dict = create_role_assignment_input_instance.to_dict()
# create an instance of CreateRoleAssignmentInput from a dict
create_role_assignment_input_from_dict = CreateRoleAssignmentInput.from_dict(create_role_assignment_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


