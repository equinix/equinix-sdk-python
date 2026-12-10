# RoleAssignment

An assignment of a Role to a principal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_assignment_id** | **str** | Uniquely identifies an access policy within a project. | 
**project_id** | **str** | Globally unique identifier of a project. | 
**principal** | [**RoleAssignmentPrincipal**](RoleAssignmentPrincipal.md) |  | 
**role_id** | **str** | Uniquely identifies an access policy within a project. | 
**role_name** | **str** | Name of the Role assigned to the principal | 
**assignment_scope** | [**RoleAssignmentAssignmentScope**](RoleAssignmentAssignmentScope.md) |  | 

## Example

```python
from equinix.services.accessv1.models.role_assignment import RoleAssignment

# TODO update the JSON string below
json = "{}"
# create an instance of RoleAssignment from a JSON string
role_assignment_instance = RoleAssignment.from_json(json)
# print the JSON string representation of the object
print(RoleAssignment.to_json())

# convert the object into a dict
role_assignment_dict = role_assignment_instance.to_dict()
# create an instance of RoleAssignment from a dict
role_assignment_from_dict = RoleAssignment.from_dict(role_assignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


