# equinix.services.unifiednotificationv2.EventsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_notifications**](EventsApi.md#get_notifications) | **POST** /notifications/v2/events/findAll | Search notification


# **get_notifications**
> EventSearchResponse get_notifications(event_search_request=event_search_request)

Search notification

Search events by search criteria

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.unifiednotificationv2
from equinix.services.unifiednotificationv2.models.event_search_request import EventSearchRequest
from equinix.services.unifiednotificationv2.models.event_search_response import EventSearchResponse
from equinix.services.unifiednotificationv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.unifiednotificationv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.unifiednotificationv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.unifiednotificationv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.unifiednotificationv2.EventsApi(api_client)
    event_search_request = equinix.services.unifiednotificationv2.EventSearchRequest() # EventSearchRequest |  (optional)

    try:
        # Search notification
        api_response = api_instance.get_notifications(event_search_request=event_search_request)
        print("The response of EventsApi->get_notifications:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EventsApi->get_notifications: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_search_request** | [**EventSearchRequest**](EventSearchRequest.md)|  | [optional] 

### Return type

[**EventSearchResponse**](EventSearchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success response |  -  |
**400** | Bad request |  -  |
**403** | Authentication failed or user doesn&#39;t have permissions for requested operation. |  -  |
**500** | Something went wrong. Please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

