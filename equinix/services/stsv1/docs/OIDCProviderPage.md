# OIDCProviderPage

A paginated list of OIDC providers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[OIDCProvider]**](OIDCProvider.md) | A list of OIDC providers. | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.stsv1.models.oidc_provider_page import OIDCProviderPage

# TODO update the JSON string below
json = "{}"
# create an instance of OIDCProviderPage from a JSON string
oidc_provider_page_instance = OIDCProviderPage.from_json(json)
# print the JSON string representation of the object
print(OIDCProviderPage.to_json())

# convert the object into a dict
oidc_provider_page_dict = oidc_provider_page_instance.to_dict()
# create an instance of OIDCProviderPage from a dict
oidc_provider_page_from_dict = OIDCProviderPage.from_dict(oidc_provider_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


