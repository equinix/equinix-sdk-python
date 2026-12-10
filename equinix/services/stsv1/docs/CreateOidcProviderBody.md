# CreateOidcProviderBody

Request body for registering a new OIDC provider.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | A human-friendly name for the identity provider. | 
**trusted_client_ids** | **List[str]** | List of OAuth 2.0 client ids for this provider that are permitted to exchange ID tokens for access tokens. The value of the &#x60;aud&#x60; claim in an ID token is checked against this list during token exchange. | 
**group_membership_claim** | **str** | Name of the claim in the ID tokens provided by this OIDC issuer whose value the STS should interpret as containing a user&#39;s group memberships, for authorization purposes. The value of the group membership claim in an ID token must be an array of strings, where each string is a unique, non-reassignable identifier for a group. When this property is not set, the STS does not interpret any claim from this provider as a group membership claim. | [optional] 
**issuer_location** | **str** | The OIDC issuer location URL. | 
**idp_prefix** | **str** |  | 

## Example

```python
from equinix.services.stsv1.models.create_oidc_provider_body import CreateOidcProviderBody

# TODO update the JSON string below
json = "{}"
# create an instance of CreateOidcProviderBody from a JSON string
create_oidc_provider_body_instance = CreateOidcProviderBody.from_json(json)
# print the JSON string representation of the object
print(CreateOidcProviderBody.to_json())

# convert the object into a dict
create_oidc_provider_body_dict = create_oidc_provider_body_instance.to_dict()
# create an instance of CreateOidcProviderBody from a dict
create_oidc_provider_body_from_dict = CreateOidcProviderBody.from_dict(create_oidc_provider_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


