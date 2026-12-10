# equinix.services.basv2.BillingAccountApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_billing_account_by_account_id**](BillingAccountApi.md#get_billing_account_by_account_id) | **GET** /billing/v2/billingAccounts/{accountId} | Get Billing account detail by account id
[**get_billing_account_by_account_number**](BillingAccountApi.md#get_billing_account_by_account_number) | **GET** /billing/v2/billingAccounts/accountNumber/{accountNumber} | Get billing account detail by account number
[**search_billing_account**](BillingAccountApi.md#search_billing_account) | **POST** /billing/v2/billingAccounts/search | Get customer&#39;s billing accounts


# **get_billing_account_by_account_id**
> BillingAccount get_billing_account_by_account_id(account_id)

Get Billing account detail by account id

Get billing account detail by account id

### Example

* Bearer Authentication (bearerAuth):

```python
import equinix.services.basv2
from equinix.services.basv2.models.billing_account import BillingAccount
from equinix.services.basv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.basv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: bearerAuth
configuration = equinix.services.basv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.basv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.basv2.BillingAccountApi(api_client)
    account_id = 'C-12345' # str | Billing Account Id

    try:
        # Get Billing account detail by account id
        api_response = api_instance.get_billing_account_by_account_id(account_id)
        print("The response of BillingAccountApi->get_billing_account_by_account_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingAccountApi->get_billing_account_by_account_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **str**| Billing Account Id | 

### Return type

[**BillingAccount**](BillingAccount.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Billing account detail |  -  |
**401** | Unauthorized access |  -  |
**403** | Forbidden access |  -  |
**404** | Account not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_billing_account_by_account_number**
> BillingAccount get_billing_account_by_account_number(account_number)

Get billing account detail by account number

Get billing account detail by account number

### Example

* Bearer Authentication (bearerAuth):

```python
import equinix.services.basv2
from equinix.services.basv2.models.billing_account import BillingAccount
from equinix.services.basv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.basv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: bearerAuth
configuration = equinix.services.basv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.basv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.basv2.BillingAccountApi(api_client)
    account_number = '12345' # str | Billing account number

    try:
        # Get billing account detail by account number
        api_response = api_instance.get_billing_account_by_account_number(account_number)
        print("The response of BillingAccountApi->get_billing_account_by_account_number:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingAccountApi->get_billing_account_by_account_number: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Billing account number | 

### Return type

[**BillingAccount**](BillingAccount.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Billing account detail |  -  |
**401** | Unauthorized access |  -  |
**403** | Forbidden access |  -  |
**404** | Account not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_billing_account**
> SearchResponse search_billing_account(search_request=search_request)

Get customer's billing accounts

Get customer's billing accounts

### Example

* Bearer Authentication (bearerAuth):

```python
import equinix.services.basv2
from equinix.services.basv2.models.search_request import SearchRequest
from equinix.services.basv2.models.search_response import SearchResponse
from equinix.services.basv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.basv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: bearerAuth
configuration = equinix.services.basv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.basv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.basv2.BillingAccountApi(api_client)
    search_request = equinix.services.basv2.SearchRequest() # SearchRequest |  (optional)

    try:
        # Get customer's billing accounts
        api_response = api_instance.search_billing_account(search_request=search_request)
        print("The response of BillingAccountApi->search_billing_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingAccountApi->search_billing_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_request** | [**SearchRequest**](SearchRequest.md)|  | [optional] 

### Return type

[**SearchResponse**](SearchResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Search result of billing account |  -  |
**401** | Unauthorized access |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

