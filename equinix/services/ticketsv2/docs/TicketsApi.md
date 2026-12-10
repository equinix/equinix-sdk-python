# equinix.services.ticketsv2.TicketsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_notes_to_ticket**](TicketsApi.md#add_notes_to_ticket) | **POST** /v2/tickets/{id}/notes | Add notes to ticket
[**cancel_a_ticket**](TicketsApi.md#cancel_a_ticket) | **POST** /v2/tickets/{id}/cancel | Cancel a ticket
[**create_a_ticket**](TicketsApi.md#create_a_ticket) | **POST** /v2/tickets | Create a Ticket
[**retrieve_a_ticket**](TicketsApi.md#retrieve_a_ticket) | **GET** /v2/tickets/{id} | Retrieve a ticket
[**update_a_ticket**](TicketsApi.md#update_a_ticket) | **PATCH** /v2/tickets/{id} | Update a Ticket


# **add_notes_to_ticket**
> add_notes_to_ticket(id, note_request)

Add notes to ticket

This method adds notes to a ticket by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ticketsv2
from equinix.services.ticketsv2.models.note_request import NoteRequest
from equinix.services.ticketsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ticketsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ticketsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ticketsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ticketsv2.TicketsApi(api_client)
    id = 'id_example' # str | Identifier of the ticket
    note_request = equinix.services.ticketsv2.NoteRequest() # NoteRequest | Add a note

    try:
        # Add notes to ticket
        api_instance.add_notes_to_ticket(id, note_request)
    except Exception as e:
        print("Exception when calling TicketsApi->add_notes_to_ticket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Identifier of the ticket | 
 **note_request** | [**NoteRequest**](NoteRequest.md)| Add a note | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  * Location - Location of a ticket <br>  |
**202** | Accepted |  * Location - Location of a ticket <br>  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_a_ticket**
> cancel_a_ticket(id, tickets_cancel)

Cancel a ticket

This method cancels a ticket by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ticketsv2
from equinix.services.ticketsv2.models.tickets_cancel import TicketsCancel
from equinix.services.ticketsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ticketsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ticketsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ticketsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ticketsv2.TicketsApi(api_client)
    id = 'id_example' # str | Identifier of the ticket.
    tickets_cancel = equinix.services.ticketsv2.TicketsCancel() # TicketsCancel | The ticket to be cancelled.

    try:
        # Cancel a ticket
        api_instance.cancel_a_ticket(id, tickets_cancel)
    except Exception as e:
        print("Exception when calling TicketsApi->cancel_a_ticket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Identifier of the ticket. | 
 **tickets_cancel** | [**TicketsCancel**](TicketsCancel.md)| The ticket to be cancelled. | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  * Location - Location of a ticket <br>  |
**204** | No Content |  * Location - Location of a ticket <br>  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_a_ticket**
> create_a_ticket(tickets_create=tickets_create)

Create a Ticket

This method creates a ticket at locations where a user has trouble ticket ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ticketsv2
from equinix.services.ticketsv2.models.tickets_create import TicketsCreate
from equinix.services.ticketsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ticketsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ticketsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ticketsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ticketsv2.TicketsApi(api_client)
    tickets_create = equinix.services.ticketsv2.TicketsCreate() # TicketsCreate |  (optional)

    try:
        # Create a Ticket
        api_instance.create_a_ticket(tickets_create=tickets_create)
    except Exception as e:
        print("Exception when calling TicketsApi->create_a_ticket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tickets_create** | [**TicketsCreate**](TicketsCreate.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  * Location - Location of a ticket <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_a_ticket**
> Tickets retrieve_a_ticket(id)

Retrieve a ticket

This method retrieves a ticket by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ticketsv2
from equinix.services.ticketsv2.models.tickets import Tickets
from equinix.services.ticketsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ticketsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ticketsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ticketsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ticketsv2.TicketsApi(api_client)
    id = 'id_example' # str | Identifier of the ticket.

    try:
        # Retrieve a ticket
        api_response = api_instance.retrieve_a_ticket(id)
        print("The response of TicketsApi->retrieve_a_ticket:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TicketsApi->retrieve_a_ticket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Identifier of the ticket. | 

### Return type

[**Tickets**](Tickets.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_ticket**
> update_a_ticket(id, tickets_modify)

Update a Ticket

This method updates a ticket by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.ticketsv2
from equinix.services.ticketsv2.models.tickets_modify import TicketsModify
from equinix.services.ticketsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.ticketsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.ticketsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.ticketsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.ticketsv2.TicketsApi(api_client)
    id = 'id_example' # str | Identifier of the ticket.
    tickets_modify = equinix.services.ticketsv2.TicketsModify() # TicketsModify | The ticket to be updated

    try:
        # Update a Ticket
        api_instance.update_a_ticket(id, tickets_modify)
    except Exception as e:
        print("Exception when calling TicketsApi->update_a_ticket: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| Identifier of the ticket. | 
 **tickets_modify** | [**TicketsModify**](TicketsModify.md)| The ticket to be updated | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  * Location - Location of a ticket <br>  |
**204** | No Content |  * Location - Location of a ticket <br>  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

