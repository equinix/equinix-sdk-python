# RoleDetails

A named set of Role Actions that can be granted to a principal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role_id** | **str** | Uniquely identifies an access policy within a project. | 
**name** | **str** |  | 
**description** | **str** |  | 
**assignment_scope_types** | **List[str]** | This Role may be assigned to a scope of any of these types. | 
**permissions** | [**List[RoleDetailsPermissionsInner]**](RoleDetailsPermissionsInner.md) | List of permissions assigned to this role | 

## Example

```python
from equinix.services.accessv1.models.role_details import RoleDetails

# TODO update the JSON string below
json = "{}"
# create an instance of RoleDetails from a JSON string
role_details_instance = RoleDetails.from_json(json)
# print the JSON string representation of the object
print(RoleDetails.to_json())

# convert the object into a dict
role_details_dict = role_details_instance.to_dict()
# create an instance of RoleDetails from a dict
role_details_from_dict = RoleDetails.from_dict(role_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


