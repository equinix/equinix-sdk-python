# RoleAssignmentPrincipal

The principal assigned to a Role as provided in the `sub` claim of the access JWT

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from equinix.services.accessv1.models.role_assignment_principal import RoleAssignmentPrincipal

# TODO update the JSON string below
json = "{}"
# create an instance of RoleAssignmentPrincipal from a JSON string
role_assignment_principal_instance = RoleAssignmentPrincipal.from_json(json)
# print the JSON string representation of the object
print(RoleAssignmentPrincipal.to_json())

# convert the object into a dict
role_assignment_principal_dict = role_assignment_principal_instance.to_dict()
# create an instance of RoleAssignmentPrincipal from a dict
role_assignment_principal_from_dict = RoleAssignmentPrincipal.from_dict(role_assignment_principal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


