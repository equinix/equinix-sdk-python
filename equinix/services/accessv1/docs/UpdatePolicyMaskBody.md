# UpdatePolicyMaskBody

Request body for updating a policy mask.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**managed_policies** | [**PolicyMaskAllOfManagedPolicies**](PolicyMaskAllOfManagedPolicies.md) |  | [optional] 
**managed_permission_sets** | [**PolicyMaskAllOfManagedPermissionSets**](PolicyMaskAllOfManagedPermissionSets.md) |  | [optional] 
**subtract** | [**CreatePolicyMaskBodySubtract**](CreatePolicyMaskBodySubtract.md) |  | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**description** | **str** |  | [optional] 
**last_rev** | **str** | An opaque string that represents the expected revision of a given resource. This is provided when a resource is   updated so that if a concurrent update has occurred since the resource was read, then the collision will be detected. | 

## Example

```python
from equinix.services.accessv1.models.update_policy_mask_body import UpdatePolicyMaskBody

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePolicyMaskBody from a JSON string
update_policy_mask_body_instance = UpdatePolicyMaskBody.from_json(json)
# print the JSON string representation of the object
print(UpdatePolicyMaskBody.to_json())

# convert the object into a dict
update_policy_mask_body_dict = update_policy_mask_body_instance.to_dict()
# create an instance of UpdatePolicyMaskBody from a dict
update_policy_mask_body_from_dict = UpdatePolicyMaskBody.from_dict(update_policy_mask_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


