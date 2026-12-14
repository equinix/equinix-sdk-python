# PolicyMask

A project-scoped policy mask controlling which managed policies and permission sets    are available within a project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**managed_permission_sets** | [**PolicyMaskAllOfManagedPermissionSets**](PolicyMaskAllOfManagedPermissionSets.md) |  | [optional] 
**updated_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | [optional] 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 
**ern** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
**disabled_policy** | [**AccessPolicyDisabledPolicy**](AccessPolicyDisabledPolicy.md) |  | [optional] 
**updated_by** | **str** | A string indicating the principal who last invoked an operation to update the resource. | [optional] 
**policy_mask_id** | **str** | Uniquely identifies a policy mask globally or within a governing project. | 
**managed_policies** | [**PolicyMaskAllOfManagedPolicies**](PolicyMaskAllOfManagedPolicies.md) |  | [optional] 
**subtract** | [**CreatePolicyMaskBodySubtract**](CreatePolicyMaskBodySubtract.md) |  | [optional] 

## Example

```python
from equinix.services.accessv1.models.policy_mask import PolicyMask

# TODO update the JSON string below
json = "{}"
# create an instance of PolicyMask from a JSON string
policy_mask_instance = PolicyMask.from_json(json)
# print the JSON string representation of the object
print(PolicyMask.to_json())

# convert the object into a dict
policy_mask_dict = policy_mask_instance.to_dict()
# create an instance of PolicyMask from a dict
policy_mask_from_dict = PolicyMask.from_dict(policy_mask_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


