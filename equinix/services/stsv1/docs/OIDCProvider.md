# OIDCProvider

Represents a trust relationship with an OpenID Connect Identity Provider.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**jwks** | [**OIDCProviderJwks**](OIDCProviderJwks.md) |  | 
**idp_id** | **str** | Uniquely identifies a trusted Identity Provider within a root project. | 
**updated_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | 
**issuer_location** | **str** | The OIDC issuer location URL. | 
**name** | **str** | A human-friendly name for the identity provider. | 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | 
**issuer_uri** | **str** | The value of the &#x60;iss&#x60; claim as returned by this provider. Must be unique within the root project. | 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 
**updated_by** | **str** | A string indicating the principal who last invoked an operation to update the resource. | [optional] 
**status** | [**ProviderStatus**](ProviderStatus.md) |  | 
**group_membership_claim** | **str** | Name of the claim in the ID tokens provided by this OIDC issuer whose value the STS should interpret as containing a user&#39;s group memberships, for authorization purposes. The value of the group membership claim in an ID token must be an array of strings, where each string is a unique, non-reassignable identifier for a group. When this property is not set, the STS does not interpret any claim from this provider as a group membership claim. | [optional] 
**trusted_client_ids** | **List[str]** | List of OAuth 2.0 client ids for this provider that are permitted to exchange ID tokens for access tokens. The value of the &#x60;aud&#x60; claim in an ID token is checked against this list during token exchange. | 
**jwks_retrieved_at** | **str** | Timestamp string formatted like: \&quot;2025-02-13T17:10:00.864707507Z\&quot;. | 

## Example

```python
from equinix.services.stsv1.models.oidc_provider import OIDCProvider

# TODO update the JSON string below
json = "{}"
# create an instance of OIDCProvider from a JSON string
oidc_provider_instance = OIDCProvider.from_json(json)
# print the JSON string representation of the object
print(OIDCProvider.to_json())

# convert the object into a dict
oidc_provider_dict = oidc_provider_instance.to_dict()
# create an instance of OIDCProvider from a dict
oidc_provider_from_dict = OIDCProvider.from_dict(oidc_provider_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


