# PatchOidcProviderBodyGroupMembershipClaim

Name of the claim in the ID tokens provided by this OIDC issuer whose value the STS should interpret as containing a user's group memberships, for authorization purposes. The value of the group membership claim in an ID token must be an array of strings, where each string is a unique, non-reassignable identifier for a group. When this property is not set, the STS does not interpret any claim from this provider as a group membership claim.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unset** | **object** |  | 

## Example

```python
from equinix.services.stsv1.models.patch_oidc_provider_body_group_membership_claim import PatchOidcProviderBodyGroupMembershipClaim

# TODO update the JSON string below
json = "{}"
# create an instance of PatchOidcProviderBodyGroupMembershipClaim from a JSON string
patch_oidc_provider_body_group_membership_claim_instance = PatchOidcProviderBodyGroupMembershipClaim.from_json(json)
# print the JSON string representation of the object
print(PatchOidcProviderBodyGroupMembershipClaim.to_json())

# convert the object into a dict
patch_oidc_provider_body_group_membership_claim_dict = patch_oidc_provider_body_group_membership_claim_instance.to_dict()
# create an instance of PatchOidcProviderBodyGroupMembershipClaim from a dict
patch_oidc_provider_body_group_membership_claim_from_dict = PatchOidcProviderBodyGroupMembershipClaim.from_dict(patch_oidc_provider_body_group_membership_claim_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


