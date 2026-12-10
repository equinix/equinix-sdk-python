# UpdatePrincipalPolicyBody

Request body for updating a principal policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permissions** | [**List[ManagedPermissionSetRef]**](ManagedPermissionSetRef.md) |  | 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**description** | **str** |  | [optional] 
**allow_bad_refs** | [**UpdatePrincipalPolicyBodyAllowBadRefs**](UpdatePrincipalPolicyBodyAllowBadRefs.md) |  | [optional] 
**last_rev** | **str** | An opaque string that represents the expected revision of a given resource. This is provided when a resource is   updated so that if a concurrent update has occurred since the resource was read, then the collision will be detected. | 

## Example

```python
from equinix.services.accessv1.models.update_principal_policy_body import UpdatePrincipalPolicyBody

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePrincipalPolicyBody from a JSON string
update_principal_policy_body_instance = UpdatePrincipalPolicyBody.from_json(json)
# print the JSON string representation of the object
print(UpdatePrincipalPolicyBody.to_json())

# convert the object into a dict
update_principal_policy_body_dict = update_principal_policy_body_instance.to_dict()
# create an instance of UpdatePrincipalPolicyBody from a dict
update_principal_policy_body_from_dict = UpdatePrincipalPolicyBody.from_dict(update_principal_policy_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


