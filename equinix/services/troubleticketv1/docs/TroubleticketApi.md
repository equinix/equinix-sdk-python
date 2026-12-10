# equinix.services.troubleticketv1.TroubleticketApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_location**](TroubleticketApi.md#get_location) | **GET** /v1/orders/troubleticket/locations | Get Locations(ibx, cage) Details for Trouble Ticket  Based on Trouble Ticket Permission for User
[**get_trouble_ticket_type**](TroubleticketApi.md#get_trouble_ticket_type) | **GET** /v1/orders/troubleticket/types | Get list of all Equinix Trouble Ticket Types
[**place_trouble_ticket_order**](TroubleticketApi.md#place_trouble_ticket_order) | **POST** /v1/orders/troubleticket | If you are experiencing an issue that is impacting your service, please enter your information and submit a trouble ticket


# **get_location**
> GetLocation200Response get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)

Get Locations(ibx, cage) Details for Trouble Ticket  Based on Trouble Ticket Permission for User

This API returns list of permissible to ibx/cage/account/cabinets

### Example


```python
import equinix.services.troubleticketv1
from equinix.services.troubleticketv1.models.get_location200_response import GetLocation200Response
from equinix.services.troubleticketv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.troubleticketv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.troubleticketv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.troubleticketv1.TroubleticketApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    detail = False # bool | When enable this flag returns detailed permission with Cage & Cabinets. (optional) (default to False)
    ibxs = 'ibxs_example' # str | CH1 (optional)
    cages = 'cages_example' # str | Eg: CH1:01:0101 (optional)

    try:
        # Get Locations(ibx, cage) Details for Trouble Ticket  Based on Trouble Ticket Permission for User
        api_response = api_instance.get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)
        print("The response of TroubleticketApi->get_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TroubleticketApi->get_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **detail** | **bool**| When enable this flag returns detailed permission with Cage &amp; Cabinets. | [optional] [default to False]
 **ibxs** | **str**| CH1 | [optional] 
 **cages** | **str**| Eg: CH1:01:0101 | [optional] 

### Return type

[**GetLocation200Response**](GetLocation200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Return list of Ibx, Cage, Cabinets where user has access |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trouble_ticket_type**
> GetTroubleTicketType200Response get_trouble_ticket_type(authorization, category=category)

Get list of all Equinix Trouble Ticket Types

This operation will return all Equinix trouble ticket problems categories and corresponding details. API can be filtered by trouble ticket category.

### Example


```python
import equinix.services.troubleticketv1
from equinix.services.troubleticketv1.models.get_trouble_ticket_type200_response import GetTroubleTicketType200Response
from equinix.services.troubleticketv1.models.get_trouble_ticket_type_category_parameter import GetTroubleTicketTypeCategoryParameter
from equinix.services.troubleticketv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.troubleticketv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.troubleticketv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.troubleticketv1.TroubleticketApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    category = equinix.services.troubleticketv1.GetTroubleTicketTypeCategoryParameter() # GetTroubleTicketTypeCategoryParameter | To get results by trouble ticket category. (optional)

    try:
        # Get list of all Equinix Trouble Ticket Types
        api_response = api_instance.get_trouble_ticket_type(authorization, category=category)
        print("The response of TroubleticketApi->get_trouble_ticket_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TroubleticketApi->get_trouble_ticket_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **category** | [**GetTroubleTicketTypeCategoryParameter**](.md)| To get results by trouble ticket category. | [optional] 

### Return type

[**GetTroubleTicketType200Response**](GetTroubleTicketType200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns Trouble Ticket Problem Types |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_trouble_ticket_order**
> TroubleTicketResponse place_trouble_ticket_order(authorization, body=body)

If you are experiencing an issue that is impacting your service, please enter your information and submit a trouble ticket

If you are experiencing an issue that is impacting your service, please enter your information and submit a trouble ticket

### Example


```python
import equinix.services.troubleticketv1
from equinix.services.troubleticketv1.models.trouble_ticket_order_request import TroubleTicketOrderRequest
from equinix.services.troubleticketv1.models.trouble_ticket_response import TroubleTicketResponse
from equinix.services.troubleticketv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.troubleticketv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.troubleticketv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.troubleticketv1.TroubleticketApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.troubleticketv1.TroubleTicketOrderRequest() # TroubleTicketOrderRequest |  (optional)

    try:
        # If you are experiencing an issue that is impacting your service, please enter your information and submit a trouble ticket
        api_response = api_instance.place_trouble_ticket_order(authorization, body=body)
        print("The response of TroubleticketApi->place_trouble_ticket_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TroubleticketApi->place_trouble_ticket_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**TroubleTicketOrderRequest**](TroubleTicketOrderRequest.md)|  | [optional] 

### Return type

[**TroubleTicketResponse**](TroubleTicketResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created Trouble Ticket Order Successfully |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

