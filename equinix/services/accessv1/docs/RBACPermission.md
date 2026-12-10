# RBACPermission

The action mapping to access-mgmt permissions, used when performing authz via role-assignment token scope.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permission** | **str** |  | 
**permission_resource_type** | **str** |  | 

## Example

```python
from equinix.services.accessv1.models.rbac_permission import RBACPermission

# TODO update the JSON string below
json = "{}"
# create an instance of RBACPermission from a JSON string
rbac_permission_instance = RBACPermission.from_json(json)
# print the JSON string representation of the object
print(RBACPermission.to_json())

# convert the object into a dict
rbac_permission_dict = rbac_permission_instance.to_dict()
# create an instance of RBACPermission from a dict
rbac_permission_from_dict = RBACPermission.from_dict(rbac_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


