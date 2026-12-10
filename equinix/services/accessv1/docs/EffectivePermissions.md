# EffectivePermissions

The effective permissions granted to a principal within a project for a service.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**principal_id** | **str** | Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. | 
**project_id** | **str** | Globally unique identifier of a project. | 
**service_id** | **str** | Fully qualified, universally unique id of a service. Starts with the NamespaceId. Formatted like   \&quot;service:&amp;lt;namespace&amp;gt;/&amp;lt;service&amp;gt;\&quot;. | 
**access_policy_ids** | [**List[ListGrantsAccessPolicyIdParameterOneOf]**](ListGrantsAccessPolicyIdParameterOneOf.md) |  | [optional] 
**permissions** | [**List[EffectivePermissionsPermissionsInner]**](EffectivePermissionsPermissionsInner.md) |  | 

## Example

```python
from equinix.services.accessv1.models.effective_permissions import EffectivePermissions

# TODO update the JSON string below
json = "{}"
# create an instance of EffectivePermissions from a JSON string
effective_permissions_instance = EffectivePermissions.from_json(json)
# print the JSON string representation of the object
print(EffectivePermissions.to_json())

# convert the object into a dict
effective_permissions_dict = effective_permissions_instance.to_dict()
# create an instance of EffectivePermissions from a dict
effective_permissions_from_dict = EffectivePermissions.from_dict(effective_permissions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


