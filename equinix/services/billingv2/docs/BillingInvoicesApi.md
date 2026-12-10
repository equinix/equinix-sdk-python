# equinix.services.billingv2.BillingInvoicesApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**retrieve_billing_details**](BillingInvoicesApi.md#retrieve_billing_details) | **GET** /v2/invoices/details | Retrieve billing details
[**retrieve_billing_summary**](BillingInvoicesApi.md#retrieve_billing_summary) | **GET** /v2/invoices | Retrieve billing summary


# **retrieve_billing_details**
> InvoiceResponse retrieve_billing_details(start_date=start_date, end_date=end_date, account_numbers=account_numbers, transaction_ids=transaction_ids, offset=offset, limit=limit)

Retrieve billing details

This method retrieves detailed invoice or credit memo information based on date range, account number or transactions ID for a user with billing viewing permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.billingv2
from equinix.services.billingv2.models.invoice_response import InvoiceResponse
from equinix.services.billingv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.billingv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.billingv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.billingv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.billingv2.BillingInvoicesApi(api_client)
    start_date = '2021-09-17' # date | Start date of invoice in `YYYY-MM-DD` format (optional)
    end_date = '2021-10-17' # date | End date of invoice in `YYYY-MM-DD` format (optional)
    account_numbers = ['account_numbers_example'] # List[str] | List of accounts to be filtered (optional)
    transaction_ids = ['transaction_ids_example'] # List[str] | List of transactions to be filtered (optional)
    offset = 0 # int | Use offset to control the number of records to be skipped in the response. (optional) (default to 0)
    limit = 10 # int | Use limit to restrict the number of records in the response. (optional) (default to 10)

    try:
        # Retrieve billing details
        api_response = api_instance.retrieve_billing_details(start_date=start_date, end_date=end_date, account_numbers=account_numbers, transaction_ids=transaction_ids, offset=offset, limit=limit)
        print("The response of BillingInvoicesApi->retrieve_billing_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingInvoicesApi->retrieve_billing_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| Start date of invoice in &#x60;YYYY-MM-DD&#x60; format | [optional] 
 **end_date** | **date**| End date of invoice in &#x60;YYYY-MM-DD&#x60; format | [optional] 
 **account_numbers** | [**List[str]**](str.md)| List of accounts to be filtered | [optional] 
 **transaction_ids** | [**List[str]**](str.md)| List of transactions to be filtered | [optional] 
 **offset** | **int**| Use offset to control the number of records to be skipped in the response. | [optional] [default to 0]
 **limit** | **int**| Use limit to restrict the number of records in the response. | [optional] [default to 10]

### Return type

[**InvoiceResponse**](InvoiceResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_billing_summary**
> InvoiceSummaryResponse retrieve_billing_summary(start_date=start_date, end_date=end_date, account_numbers=account_numbers, transaction_ids=transaction_ids, offset=offset, limit=limit)

Retrieve billing summary

This method retrieves a summary invoice or credit memo information based on date range, account number or transactions ID for a user with billing viewing permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.billingv2
from equinix.services.billingv2.models.invoice_summary_response import InvoiceSummaryResponse
from equinix.services.billingv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.billingv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.billingv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.billingv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.billingv2.BillingInvoicesApi(api_client)
    start_date = '2021-09-17' # date | Start date of invoice in `YYYY-MM-DD` format (optional)
    end_date = '2021-10-17' # date | End date of invoice in `YYYY-MM-DD` format (optional)
    account_numbers = ['account_numbers_example'] # List[str] | List of accounts to be filtered (optional)
    transaction_ids = ['transaction_ids_example'] # List[str] | List of transactions to be filtered (optional)
    offset = 0 # int | Use offset to control the number of records to be skipped in the response. (optional) (default to 0)
    limit = 10 # int | Use limit to restrict the number of records in the response. (optional) (default to 10)

    try:
        # Retrieve billing summary
        api_response = api_instance.retrieve_billing_summary(start_date=start_date, end_date=end_date, account_numbers=account_numbers, transaction_ids=transaction_ids, offset=offset, limit=limit)
        print("The response of BillingInvoicesApi->retrieve_billing_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingInvoicesApi->retrieve_billing_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_date** | **date**| Start date of invoice in &#x60;YYYY-MM-DD&#x60; format | [optional] 
 **end_date** | **date**| End date of invoice in &#x60;YYYY-MM-DD&#x60; format | [optional] 
 **account_numbers** | [**List[str]**](str.md)| List of accounts to be filtered | [optional] 
 **transaction_ids** | [**List[str]**](str.md)| List of transactions to be filtered | [optional] 
 **offset** | **int**| Use offset to control the number of records to be skipped in the response. | [optional] [default to 0]
 **limit** | **int**| Use limit to restrict the number of records in the response. | [optional] [default to 10]

### Return type

[**InvoiceSummaryResponse**](InvoiceSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

