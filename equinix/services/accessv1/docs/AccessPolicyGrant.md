# AccessPolicyGrant

A grant associating a grantee with an access policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grant_id** | **str** | Uniquely identifies an access policy grant. | 
**access_policy_id** | [**ListGrantsAccessPolicyIdParameterOneOf**](ListGrantsAccessPolicyIdParameterOneOf.md) |  | 
**access_policy_ern** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
**grantee** | [**Grantee**](Grantee.md) |  | 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | 

## Example

```python
from equinix.services.accessv1.models.access_policy_grant import AccessPolicyGrant

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPolicyGrant from a JSON string
access_policy_grant_instance = AccessPolicyGrant.from_json(json)
# print the JSON string representation of the object
print(AccessPolicyGrant.to_json())

# convert the object into a dict
access_policy_grant_dict = access_policy_grant_instance.to_dict()
# create an instance of AccessPolicyGrant from a dict
access_policy_grant_from_dict = AccessPolicyGrant.from_dict(access_policy_grant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


