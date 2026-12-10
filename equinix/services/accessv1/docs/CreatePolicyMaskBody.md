# CreatePolicyMaskBody

Request body for creating a policy mask.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**managed_policies** | [**CreatePolicyMaskBodyManagedPolicies**](CreatePolicyMaskBodyManagedPolicies.md) |  | [optional] 
**managed_permission_sets** | [**CreatePolicyMaskBodyManagedPermissionSets**](CreatePolicyMaskBodyManagedPermissionSets.md) |  | [optional] 
**subtract** | [**CreatePolicyMaskBodySubtract**](CreatePolicyMaskBodySubtract.md) |  | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**description** | **str** |  | [optional] 
**policy_mask_id** | **str** | Uniquely identifies a policy mask globally or within a governing project. | 

## Example

```python
from equinix.services.accessv1.models.create_policy_mask_body import CreatePolicyMaskBody

# TODO update the JSON string below
json = "{}"
# create an instance of CreatePolicyMaskBody from a JSON string
create_policy_mask_body_instance = CreatePolicyMaskBody.from_json(json)
# print the JSON string representation of the object
print(CreatePolicyMaskBody.to_json())

# convert the object into a dict
create_policy_mask_body_dict = create_policy_mask_body_instance.to_dict()
# create an instance of CreatePolicyMaskBody from a dict
create_policy_mask_body_from_dict = CreatePolicyMaskBody.from_dict(create_policy_mask_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


