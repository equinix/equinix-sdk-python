# PrincipalPolicy

A policy specific to a principal within a governance domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**updated_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**user_principal** | **str** | Globally unique string identifier for a principal formatted like \&quot;principal:...\&quot;. | 
**permissions** | [**List[ManagedPermissionSetRef]**](ManagedPermissionSetRef.md) |  | 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | [optional] 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 
**approved_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**disabled_policy** | [**AccessPolicyDisabledPolicy**](AccessPolicyDisabledPolicy.md) |  | [optional] 
**updated_by** | **str** | A string indicating the principal who last invoked an operation to update the resource. | [optional] 
**approved_by** | **str** | A string indicating the principal who invoked an operation to approve the resource. | [optional] 

## Example

```python
from equinix.services.accessv1.models.principal_policy import PrincipalPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of PrincipalPolicy from a JSON string
principal_policy_instance = PrincipalPolicy.from_json(json)
# print the JSON string representation of the object
print(PrincipalPolicy.to_json())

# convert the object into a dict
principal_policy_dict = principal_policy_instance.to_dict()
# create an instance of PrincipalPolicy from a dict
principal_policy_from_dict = PrincipalPolicy.from_dict(principal_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


