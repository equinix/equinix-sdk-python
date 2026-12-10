# OpenIdConfiguration

An OpenID Connect discovery document (RFC 8414).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issuer** | **str** | Issuer identifier URI. | 
**jwks_uri** | **str** | URI of the JSON Web Key Set. | 
**token_endpoint** | **str** | URI of the token endpoint. | 
**claims_supported** | **List[str]** | List of claim names the provider supports. | 
**response_types_supported** | **List[str]** | List of supported response types. | 
**subject_types_supported** | **List[str]** | List of supported subject identifier types. | 
**id_token_signing_alg_values_supported** | **List[str]** | List of JWS signing algorithms supported for the ID token. | 

## Example

```python
from equinix.services.stsv1.models.open_id_configuration import OpenIdConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of OpenIdConfiguration from a JSON string
open_id_configuration_instance = OpenIdConfiguration.from_json(json)
# print the JSON string representation of the object
print(OpenIdConfiguration.to_json())

# convert the object into a dict
open_id_configuration_dict = open_id_configuration_instance.to_dict()
# create an instance of OpenIdConfiguration from a dict
open_id_configuration_from_dict = OpenIdConfiguration.from_dict(open_id_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


