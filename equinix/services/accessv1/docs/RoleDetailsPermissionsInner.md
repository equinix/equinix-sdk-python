# RoleDetailsPermissionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** | Fully-qualified name of a Role Action | 
**description** | **str** |  | 

## Example

```python
from equinix.services.accessv1.models.role_details_permissions_inner import RoleDetailsPermissionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of RoleDetailsPermissionsInner from a JSON string
role_details_permissions_inner_instance = RoleDetailsPermissionsInner.from_json(json)
# print the JSON string representation of the object
print(RoleDetailsPermissionsInner.to_json())

# convert the object into a dict
role_details_permissions_inner_dict = role_details_permissions_inner_instance.to_dict()
# create an instance of RoleDetailsPermissionsInner from a dict
role_details_permissions_inner_from_dict = RoleDetailsPermissionsInner.from_dict(role_details_permissions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


