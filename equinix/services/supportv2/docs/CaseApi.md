# equinix.services.supportv2.CaseApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_case_by_id**](CaseApi.md#cancel_case_by_id) | **POST** /support/v2/tickets/{id}/cancel | Cancel Case
[**download_attachment**](CaseApi.md#download_attachment) | **GET** /support/v2/tickets/attachment/download/{caseId}/{attachmentId} | Download an attachment by case ID and attachment ID
[**get_case_details_by_id**](CaseApi.md#get_case_details_by_id) | **GET** /support/v2/tickets/{id} | Get Case Details
[**get_email_details_by_case_number**](CaseApi.md#get_email_details_by_case_number) | **GET** /support/v1/tickets/emailDetails/{emailId}/caseNumber/{caseNumber} | Get email details by email ID and case number
[**get_ticket_code_request_schema**](CaseApi.md#get_ticket_code_request_schema) | **GET** /support/v2/tickets/codes/{code}/schema | Get Request Schema And Example By Ticket Code
[**list_ticket_codes**](CaseApi.md#list_ticket_codes) | **GET** /support/v2/tickets/codes | Get Ticket Codes
[**modify_case_by_id**](CaseApi.md#modify_case_by_id) | **POST** /support/v2/tickets/{id}/notes | Modify Case
[**modify_ticket_details_by_case_number**](CaseApi.md#modify_ticket_details_by_case_number) | **POST** /support/v1/tickets/{caseNumber}/notes | Modify a case by case number
[**submit_case**](CaseApi.md#submit_case) | **POST** /support/v2/tickets | Create case


# **cancel_case_by_id**
> CancelCaseResponse cancel_case_by_id(id, cancel_case=cancel_case)

Cancel Case

Cancels an existing case using its case or order number.
A cancellation reason must be provided to explain why the case is being cancelled.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.cancel_case import CancelCase
from equinix.services.supportv2.models.cancel_case_response import CancelCaseResponse
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    id = '11150929' # str | Case or Order Number.
    cancel_case = {"reason":"This is a sample reason!"} # CancelCase |  (optional)

    try:
        # Cancel Case
        api_response = api_instance.cancel_case_by_id(id, cancel_case=cancel_case)
        print("The response of CaseApi->cancel_case_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->cancel_case_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Case or Order Number. | 
 **cancel_case** | [**CancelCase**](CancelCase.md)|  | [optional] 

### Return type

[**CancelCaseResponse**](CancelCaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **download_attachment**
> bytearray download_attachment(case_id, attachment_id)

Download an attachment by case ID and attachment ID

This endpoint is deprecated. Please use the [Download Attachment](/api-catalog/attachmentsv1/#tag/Attachments/operation/getAttachedFile) endpoint to download attachments.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    case_id = 'case_id_example' # str | Case Number.
    attachment_id = 'c77c5f58-a7ea-4e88-9fc4-1a2900027425' # str | Attachment ID.

    try:
        # Download an attachment by case ID and attachment ID
        api_response = api_instance.download_attachment(case_id, attachment_id)
        print("The response of CaseApi->download_attachment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->download_attachment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **case_id** | **str**| Case Number. | 
 **attachment_id** | **str**| Attachment ID. | 

### Return type

**bytearray**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream, Content-Disposition, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Deprecation -  <br>  |
**400** | Bad Request |  * Deprecation -  <br>  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  * Deprecation -  <br>  |
**404** | Not Found |  * Deprecation -  <br>  |
**409** | Conflict |  * Deprecation -  <br>  |
**500** | Internal Server Error |  * Deprecation -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_case_details_by_id**
> SingleCaseResponseV2 get_case_details_by_id(id)

Get Case Details

Retrieves detailed information for a case using its case or order number.
The response includes the current status, contacts, notes, attachments, related products and other case-specific details.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.single_case_response_v2 import SingleCaseResponseV2
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    id = '11150929' # str | Case or Order Number.

    try:
        # Get Case Details
        api_response = api_instance.get_case_details_by_id(id)
        print("The response of CaseApi->get_case_details_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->get_case_details_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Case or Order Number. | 

### Return type

[**SingleCaseResponseV2**](SingleCaseResponseV2.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_email_details_by_case_number**
> EmailDetailsResponse get_email_details_by_case_number(case_number, email_id)

Get email details by email ID and case number

This endpoint is deprecated. This method retrieves email details by email ID and case number.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.email_details_response import EmailDetailsResponse
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    case_number = 'case_number_example' # str | Case Number.
    email_id = 'email_id_example' # str | Email ID.

    try:
        # Get email details by email ID and case number
        api_response = api_instance.get_email_details_by_case_number(case_number, email_id)
        print("The response of CaseApi->get_email_details_by_case_number:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->get_email_details_by_case_number: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **case_number** | **str**| Case Number. | 
 **email_id** | **str**| Email ID. | 

### Return type

[**EmailDetailsResponse**](EmailDetailsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Deprecation -  <br>  |
**400** | Bad Request |  * Deprecation -  <br>  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  * Deprecation -  <br>  |
**404** | Not Found |  * Deprecation -  <br>  |
**409** | Conflict |  * Deprecation -  <br>  |
**500** | Internal Server Error |  * Deprecation -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ticket_code_request_schema**
> RequestSchemaResponse get_ticket_code_request_schema(code)

Get Request Schema And Example By Ticket Code

Retrieves the request payload schema and a sample request for the specified ticket code. The response defines the fields, required values, data types, and validation constraints applicable to creating a case with the selected ticket code.

The available fields, required fields, validation rules, and example values may vary depending on the ticket code. The sample request is illustrative and intended as a reference; it may differ for other ticket codes.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.request_schema_response import RequestSchemaResponse
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    code = '0000-0000' # str | The ticket code to retrieve the request payload schema and sample request payload. See GET /support/v2/tickets/codes for the list of available ticket codes.

    try:
        # Get Request Schema And Example By Ticket Code
        api_response = api_instance.get_ticket_code_request_schema(code)
        print("The response of CaseApi->get_ticket_code_request_schema:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->get_ticket_code_request_schema: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**| The ticket code to retrieve the request payload schema and sample request payload. See GET /support/v2/tickets/codes for the list of available ticket codes. | 

### Return type

[**RequestSchemaResponse**](RequestSchemaResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_ticket_codes**
> TicketCodeList list_ticket_codes(limit=limit, offset=offset, categories=categories)

Get Ticket Codes

Retrieves the ticket codes available to the authenticated user, including their classification, description, lifecycle status, and deprecation information.
Use the `categories` parameter to optionally filter codes by product category.

The response is paginated. Use the `limit` and `offset` query parameters to page through the results, or follow the `next` and `previous` links returned in the `pagination` object.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.list_ticket_codes_categories_parameter_inner import ListTicketCodesCategoriesParameterInner
from equinix.services.supportv2.models.ticket_code_list import TicketCodeList
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    limit = 10 # int | Maximum number of ticket codes to return per page. (optional)
    offset = 0 # int | Zero-based index of the first ticket code to return. (optional)
    categories = [equinix.services.supportv2.ListTicketCodesCategoriesParameterInner()] # List[ListTicketCodesCategoriesParameterInner] | Filter results to the specified product categories. Accepts a comma-separated list (e.g. `?categories=FABRIC,NETWORK_EDGE`). Omit to return all categories permitted for the caller.  (optional)

    try:
        # Get Ticket Codes
        api_response = api_instance.list_ticket_codes(limit=limit, offset=offset, categories=categories)
        print("The response of CaseApi->list_ticket_codes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->list_ticket_codes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Maximum number of ticket codes to return per page. | [optional] 
 **offset** | **int**| Zero-based index of the first ticket code to return. | [optional] 
 **categories** | [**List[ListTicketCodesCategoriesParameterInner]**](ListTicketCodesCategoriesParameterInner.md)| Filter results to the specified product categories. Accepts a comma-separated list (e.g. &#x60;?categories&#x3D;FABRIC,NETWORK_EDGE&#x60;). Omit to return all categories permitted for the caller.  | [optional] 

### Return type

[**TicketCodeList**](TicketCodeList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **modify_case_by_id**
> ModifyTicketResponse modify_case_by_id(id, modify_case=modify_case)

Modify Case

Adds a note and optional attachments to an existing case.
To include attachments, first upload each file with the [Attachments File](/api-catalog/attachmentsv1/#tag/Attachments/operation/createAttachment) endpoint, then reference the returned values in the `attachments` array: `attachmentId` maps to `id` and `attachmentName` maps to `name`. Do not set the `purpose` query parameter on the upload request; it is not used for support cases.
Use this operation to provide additional information, updates, or supporting details related to the case.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.modify_case import ModifyCase
from equinix.services.supportv2.models.modify_ticket_response import ModifyTicketResponse
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    id = '11150929' # str | Case or Order Number.
    modify_case = {"attachments":[{"id":"c77c5f58-a7ea-4e88-9fc4-1a2900027425","name":"error-log.txt"}],"text":"This is a test notes!"} # ModifyCase |  (optional)

    try:
        # Modify Case
        api_response = api_instance.modify_case_by_id(id, modify_case=modify_case)
        print("The response of CaseApi->modify_case_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->modify_case_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Case or Order Number. | 
 **modify_case** | [**ModifyCase**](ModifyCase.md)|  | [optional] 

### Return type

[**ModifyTicketResponse**](ModifyTicketResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **modify_ticket_details_by_case_number**
> ModifyCaseResponse modify_ticket_details_by_case_number(case_number, modify_case=modify_case)

Modify a case by case number

This endpoint is deprecated. To add or update details for a case, please use the [Modify Case](#tag/Case/operation/modifyCaseById) endpoint to add or update details to a case.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.modify_case import ModifyCase
from equinix.services.supportv2.models.modify_case_response import ModifyCaseResponse
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    case_number = 'case_number_example' # str | Case number.
    modify_case = {"attachments":[{"id":"c77c5f58-a7ea-4e88-9fc4-1a2900027425","name":"error-log"}],"text":"This is a test notes!"} # ModifyCase |  (optional)

    try:
        # Modify a case by case number
        api_response = api_instance.modify_ticket_details_by_case_number(case_number, modify_case=modify_case)
        print("The response of CaseApi->modify_ticket_details_by_case_number:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->modify_ticket_details_by_case_number: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **case_number** | **str**| Case number. | 
 **modify_case** | [**ModifyCase**](ModifyCase.md)|  | [optional] 

### Return type

[**ModifyCaseResponse**](ModifyCaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  * Deprecation -  <br>  * Sunset -  <br>  |
**400** | Bad Request |  * Deprecation -  <br>  * Sunset -  <br>  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  * Deprecation -  <br>  * Sunset -  <br>  |
**404** | Not Found |  * Deprecation -  <br>  * Sunset -  <br>  |
**409** | Conflict |  * Deprecation -  <br>  * Sunset -  <br>  |
**500** | Internal Server Error |  * Deprecation -  <br>  * Sunset -  <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_case**
> TicketResponse submit_case(case=case)

Create case

Creates a new case using the specified ticket code and request details.
To ensure a valid request, first use GET /support/v2/tickets/codes to identify the
appropriate ticket code, then use GET /support/v2/tickets/codes/{code}/schema
to retrieve the fields, required values, data types, and validation rules applicable to
that ticket code.

Build the request payload based on the returned request payload schema and submit it using
this operation. The request schema is ticket code specific and should be treated as the
source of truth for the payload structure.


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportv2
from equinix.services.supportv2.models.case import Case
from equinix.services.supportv2.models.ticket_response import TicketResponse
from equinix.services.supportv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportv2.CaseApi(api_client)
    case = {"code":"0007-0001","description":"Enter description of the issue here."} # Case |  (optional)

    try:
        # Create case
        api_response = api_instance.submit_case(case=case)
        print("The response of CaseApi->submit_case:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CaseApi->submit_case: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **case** | [**Case**](Case.md)|  | [optional] 

### Return type

[**TicketResponse**](TicketResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**409** | Conflict |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

