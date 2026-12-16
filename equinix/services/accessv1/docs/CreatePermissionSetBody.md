# CreatePermissionSetBody

Request body for creating a permission set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**description** | **str** |  | [optional] 
**permissions** | [**List[UserRectSetInner]**](UserRectSetInner.md) | A set of permissions, each of which may be an inline permission, a permission set reference,   or a foreign access policy reference. | 
**intersect** | [**List[UserRectSetInner]**](UserRectSetInner.md) | Entries must appear in both the &#x60;intersect&#x60; field and the &#x60;permissions&#x60; to be in the                 results from this permission object. | [optional] 
**subtract** | [**List[InlinePermission]**](InlinePermission.md) | Entries in the &#x60;subtract&#x60; field are not included in the results from this permission                object. | [optional] 
**permission_set_id** | **str** | Uniquely identifies a PermissionSet within a project. | 
**allow_bad_refs** | [**CreatePermissionSetBodyAllowBadRefs**](CreatePermissionSetBodyAllowBadRefs.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.create_permission_set_body import CreatePermissionSetBody

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePermissionSetBody from a JSON string
create_permission_set_body_instance = CreatePermissionSetBody.from_json(json)
# print the JSON string representation of the object
print(CreatePermissionSetBody.to_json())

# convert the object into a dict
create_permission_set_body_dict = create_permission_set_body_instance.to_dict()
# create an instance of CreatePermissionSetBody from a dict
create_permission_set_body_from_dict = CreatePermissionSetBody.from_dict(create_permission_set_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


