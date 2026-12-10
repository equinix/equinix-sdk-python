# OIDCProviderJwks

TEMPORARY: In the future, the STS will retrieve the provider's JWKS via standard OIDC Discovery mechanisms, and this will not be an input parameter!.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | **List[object]** |  | 

## Example

```python
from equinix.services.stsv1.models.oidc_provider_jwks import OIDCProviderJwks

# TODO update the JSON string below
json = "{}"
# create an instance of OIDCProviderJwks from a JSON string
oidc_provider_jwks_instance = OIDCProviderJwks.from_json(json)
# print the JSON string representation of the object
print(OIDCProviderJwks.to_json())

# convert the object into a dict
oidc_provider_jwks_dict = oidc_provider_jwks_instance.to_dict()
# create an instance of OIDCProviderJwks from a dict
oidc_provider_jwks_from_dict = OIDCProviderJwks.from_dict(oidc_provider_jwks_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


