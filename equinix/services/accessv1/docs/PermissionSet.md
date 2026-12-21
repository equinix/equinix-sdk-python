# PermissionSet

A named, reusable set of permissions within a project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**updated_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**permissions** | [**List[UserRectSetInner]**](UserRectSetInner.md) | A set of permissions, each of which may be an inline permission, a permission set reference,   or a foreign access policy reference. | 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | [optional] 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 
**approved_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**ern** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
**updated_by** | **str** | A string indicating the principal who last invoked an operation to update the resource. | [optional] 
**managed** | [**AccessPolicyDisabledPolicy**](AccessPolicyDisabledPolicy.md) |  | [optional] 
**intersect** | [**List[UserRectSetInner]**](UserRectSetInner.md) | Entries must appear in both the &#x60;intersect&#x60; field and the &#x60;permissions&#x60; to be in the                 results from this permission object. | [optional] 
**subtract** | [**List[InlinePermission]**](InlinePermission.md) | Entries in the &#x60;subtract&#x60; field are not included in the results from this permission                object. | [optional] 
**permission_set_id** | [**GetPermissionSetPermissionSetIdParameterOneOf**](GetPermissionSetPermissionSetIdParameterOneOf.md) |  | 
**approved_by** | **str** | A string indicating the principal who invoked an operation to approve the resource. | [optional] 

## Example

```python
from equinix.services.accessv1.models.permission_set import PermissionSet

# TODO update the JSON string below
json = "{}"
# create an instance of PermissionSet from a JSON string
permission_set_instance = PermissionSet.from_json(json)
# print the JSON string representation of the object
print(PermissionSet.to_json())

# convert the object into a dict
permission_set_dict = permission_set_instance.to_dict()
# create an instance of PermissionSet from a dict
permission_set_from_dict = PermissionSet.from_dict(permission_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


