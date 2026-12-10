# equinix.services.internetaccessv1.AccountsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**account_agreements**](AccountsApi.md#account_agreements) | **GET** /internetAccess/v1/accounts/{accountNumber}/agreements | Lists account agreement statuses
[**list_accounts**](AccountsApi.md#list_accounts) | **GET** /internetAccess/v1/accounts | Lists accounts available for user within IBX
[**single_account**](AccountsApi.md#single_account) | **GET** /internetAccess/v1/accounts/{accountNumber} | Returns a single account


# **account_agreements**
> AccountAgreementsPage account_agreements(account_number, ibx, offset=offset, limit=limit)

Lists account agreement statuses

Account agreements for given account number.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.account_agreements_page import AccountAgreementsPage
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.AccountsApi(api_client)
    account_number = '100013200' # str | Number of account to search by
    ibx = 'WA1' # str | Agreement IBX
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Lists account agreement statuses
        api_response = api_instance.account_agreements(account_number, ibx, offset=offset, limit=limit)
        print("The response of AccountsApi->account_agreements:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->account_agreements: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Number of account to search by | 
 **ibx** | **str**| Agreement IBX | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**AccountAgreementsPage**](AccountAgreementsPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Account object |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_accounts**
> AccountPage list_accounts(operational_units_ibxs_ibx, project_project_id=project_project_id, offset=offset, limit=limit)

Lists accounts available for user within IBX

List all accounts that are available for EIA ordering in a given IBX.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.account_page import AccountPage
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.AccountsApi(api_client)
    operational_units_ibxs_ibx = 'SG1' # str | Operational Unit IBX code
    project_project_id = '7348' # str | Customer Resource Hierarchy Project identifier, for future use, not applicable in EIA on dedicated port scenario (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Lists accounts available for user within IBX
        api_response = api_instance.list_accounts(operational_units_ibxs_ibx, project_project_id=project_project_id, offset=offset, limit=limit)
        print("The response of AccountsApi->list_accounts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->list_accounts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **operational_units_ibxs_ibx** | **str**| Operational Unit IBX code | 
 **project_project_id** | **str**| Customer Resource Hierarchy Project identifier, for future use, not applicable in EIA on dedicated port scenario | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**AccountPage**](AccountPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of accounts |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **single_account**
> AccountDetails single_account(account_number)

Returns a single account

Account object for given account number.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.account_details import AccountDetails
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.AccountsApi(api_client)
    account_number = '100013200' # str | Number of account to search by

    try:
        # Returns a single account
        api_response = api_instance.single_account(account_number)
        print("The response of AccountsApi->single_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->single_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Number of account to search by | 

### Return type

[**AccountDetails**](AccountDetails.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Account object |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

