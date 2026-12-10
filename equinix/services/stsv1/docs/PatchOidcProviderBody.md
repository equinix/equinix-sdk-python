# PatchOidcProviderBody

Request body for updating an existing OIDC provider.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | A human-friendly name for the identity provider. | [optional] 
**trusted_client_ids** | **List[str]** | List of OAuth 2.0 client ids for this provider that are permitted to exchange ID tokens for access tokens. The value of the &#x60;aud&#x60; claim in an ID token is checked against this list during token exchange. | [optional] 
**group_membership_claim** | [**PatchOidcProviderBodyGroupMembershipClaim**](PatchOidcProviderBodyGroupMembershipClaim.md) |  | [optional] 
**last_rev** | **str** | An opaque string that represents the expected revision of a given resource. This is provided when a resource is   updated so that if a concurrent update has occurred since the resource was read, then the collision will be detected. | 

## Example

```python
from equinix.services.stsv1.models.patch_oidc_provider_body import PatchOidcProviderBody

# TODO update the JSON string below
json = "{}"
# create an instance of PatchOidcProviderBody from a JSON string
patch_oidc_provider_body_instance = PatchOidcProviderBody.from_json(json)
# print the JSON string representation of the object
print(PatchOidcProviderBody.to_json())

# convert the object into a dict
patch_oidc_provider_body_dict = patch_oidc_provider_body_instance.to_dict()
# create an instance of PatchOidcProviderBody from a dict
patch_oidc_provider_body_from_dict = PatchOidcProviderBody.from_dict(patch_oidc_provider_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


