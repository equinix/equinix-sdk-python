# equinix.services.diloav1.MarketplaceOrganizationsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**find_organizations**](MarketplaceOrganizationsApi.md#find_organizations) | **GET** /diloa/v1/organizations | Marketplace organizations selection


# **find_organizations**
> List[CustomerOrganization] find_organizations(location_ibx, product_type=product_type)

Marketplace organizations selection

Search organizations available in a given IBX data center.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.customer_organization import CustomerOrganization
from equinix.services.diloav1.models.find_organizations_product_type_parameter_inner import FindOrganizationsProductTypeParameterInner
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
    api_instance = equinix.services.diloav1.MarketplaceOrganizationsApi(api_client)
    location_ibx = 'AM11' # str | IBX data center identifier.
    product_type = ["CROSS_CONNECT"] # List[FindOrganizationsProductTypeParameterInner] | Product types. (optional) (default to ["CROSS_CONNECT"])

    try:
        # Marketplace organizations selection
        api_response = api_instance.find_organizations(location_ibx, product_type=product_type)
        print("The response of MarketplaceOrganizationsApi->find_organizations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MarketplaceOrganizationsApi->find_organizations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **location_ibx** | **str**| IBX data center identifier. | 
 **product_type** | [**List[FindOrganizationsProductTypeParameterInner]**](FindOrganizationsProductTypeParameterInner.md)| Product types. | [optional] [default to [&quot;CROSS_CONNECT&quot;]]

### Return type

[**List[CustomerOrganization]**](CustomerOrganization.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of available organizations |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

