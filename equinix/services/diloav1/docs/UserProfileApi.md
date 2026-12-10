# equinix.services.diloav1.UserProfileApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_beta_terms_agreement**](UserProfileApi.md#get_beta_terms_agreement) | **GET** /diloa/v1/betaTermsAgreement | Get beta terms agreement
[**update_beta_terms_agreement**](UserProfileApi.md#update_beta_terms_agreement) | **PUT** /diloa/v1/betaTermsAgreement | Update beta terms agreement


# **get_beta_terms_agreement**
> BetaTermsAgreement get_beta_terms_agreement()

Get beta terms agreement

Returns information whether the user has accepted beta terms agreement.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.beta_terms_agreement import BetaTermsAgreement
from equinix.services.diloav1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.diloav1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.diloav1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.diloav1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.diloav1.UserProfileApi(api_client)

    try:
        # Get beta terms agreement
        api_response = api_instance.get_beta_terms_agreement()
        print("The response of UserProfileApi->get_beta_terms_agreement:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UserProfileApi->get_beta_terms_agreement: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**BetaTermsAgreement**](BetaTermsAgreement.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Get beta terms agreement |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_beta_terms_agreement**
> BetaTermsAgreement update_beta_terms_agreement(beta_terms_agreement=beta_terms_agreement)

Update beta terms agreement

Updates beta terms agreement for current user.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.beta_terms_agreement import BetaTermsAgreement
from equinix.services.diloav1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.diloav1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.diloav1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.diloav1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.diloav1.UserProfileApi(api_client)
    beta_terms_agreement = equinix.services.diloav1.BetaTermsAgreement() # BetaTermsAgreement |  (optional)

    try:
        # Update beta terms agreement
        api_response = api_instance.update_beta_terms_agreement(beta_terms_agreement=beta_terms_agreement)
        print("The response of UserProfileApi->update_beta_terms_agreement:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UserProfileApi->update_beta_terms_agreement: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **beta_terms_agreement** | [**BetaTermsAgreement**](BetaTermsAgreement.md)|  | [optional] 

### Return type

[**BetaTermsAgreement**](BetaTermsAgreement.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Updated beta terms agreement |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

