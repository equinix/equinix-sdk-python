# equinix.services.fabricv4.ApplicationSubscriptionsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_app_subscription**](ApplicationSubscriptionsApi.md#create_app_subscription) | **POST** /fabric/v4/appSubscriptions | Create Subscription
[**delete_app_subscription_by_uuid**](ApplicationSubscriptionsApi.md#delete_app_subscription_by_uuid) | **DELETE** /fabric/v4/appSubscriptions/{appSubscriptionId} | Delete Subscription
[**get_app_subscription_by_uuid**](ApplicationSubscriptionsApi.md#get_app_subscription_by_uuid) | **GET** /fabric/v4/appSubscriptions/{appSubscriptionId} | Get Subscription
[**search_app_subscriptions**](ApplicationSubscriptionsApi.md#search_app_subscriptions) | **POST** /fabric/v4/appSubscriptions/search | Search Subscriptions
[**update_app_subscription_by_uuid**](ApplicationSubscriptionsApi.md#update_app_subscription_by_uuid) | **PATCH** /fabric/v4/appSubscriptions/{appSubscriptionId} | Update Subscription


# **create_app_subscription**
> AppSubscription create_app_subscription(app_subscription_post_request)

Create Subscription

This API provides capability to create user's Subscription

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.app_subscription import AppSubscription
from equinix.services.fabricv4.models.app_subscription_post_request import AppSubscriptionPostRequest
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.ApplicationSubscriptionsApi(api_client)
    app_subscription_post_request = {"type":"APP_SUBSCRIPTION","source":{"appLink":{"uuid":"e32c9c7a-0149-4582-8345-192b82aef972"},"ipSubnets":["192.168.100.0/24"]},"target":{"appService":{"uuid":"e18c15f4-c8aa-4c18-9e35-a7e9b288201d"},"geoScope":"GLOBAL","prioritization":"LATENCY"},"project":{"projectId":"71b55fef-fd2e-402f-ae3c-01d5f00bf2d4"}} # AppSubscriptionPostRequest | 

    try:
        # Create Subscription
        api_response = api_instance.create_app_subscription(app_subscription_post_request)
        print("The response of ApplicationSubscriptionsApi->create_app_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationSubscriptionsApi->create_app_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_subscription_post_request** | [**AppSubscriptionPostRequest**](AppSubscriptionPostRequest.md)|  | 

### Return type

[**AppSubscription**](AppSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | App Subscription object |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_app_subscription_by_uuid**
> AppSubscription delete_app_subscription_by_uuid(app_subscription_id)

Delete Subscription

This API provides capability to delete user's Subscription

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.app_subscription import AppSubscription
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.ApplicationSubscriptionsApi(api_client)
    app_subscription_id = UUID('20f3ef8e-d670-4236-86fa-bb0038adcfc3') # UUID | App Subscription UUID

    try:
        # Delete Subscription
        api_response = api_instance.delete_app_subscription_by_uuid(app_subscription_id)
        print("The response of ApplicationSubscriptionsApi->delete_app_subscription_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationSubscriptionsApi->delete_app_subscription_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_subscription_id** | **UUID**| App Subscription UUID | 

### Return type

[**AppSubscription**](AppSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | App Subscription object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_app_subscription_by_uuid**
> AppSubscription get_app_subscription_by_uuid(app_subscription_id)

Get Subscription

This API provides capability to retrieve user's Subscription

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.app_subscription import AppSubscription
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.ApplicationSubscriptionsApi(api_client)
    app_subscription_id = UUID('20f3ef8e-d670-4236-86fa-bb0038adcfc3') # UUID | App Subscription UUID

    try:
        # Get Subscription
        api_response = api_instance.get_app_subscription_by_uuid(app_subscription_id)
        print("The response of ApplicationSubscriptionsApi->get_app_subscription_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationSubscriptionsApi->get_app_subscription_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_subscription_id** | **UUID**| App Subscription UUID | 

### Return type

[**AppSubscription**](AppSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | App Subscription object |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_app_subscriptions**
> AppSubscriptionSearchResponse search_app_subscriptions(app_subscription_search_request)

Search Subscriptions

The API provides capability to get list of user's App Subscriptions using search criteria, including optional filtering, pagination and sorting

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.app_subscription_search_request import AppSubscriptionSearchRequest
from equinix.services.fabricv4.models.app_subscription_search_response import AppSubscriptionSearchResponse
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.ApplicationSubscriptionsApi(api_client)
    app_subscription_search_request = {"filter":{"and":[{"property":"/state","operator":"IN","values":["PROVISIONED"]},{"property":"/project/projectId","operator":"IN","values":["71b55fef-fd2e-402f-ae3c-01d5f00bf2d4"]}]},"pagination":{"offset":0,"limit":20},"sort":[{"direction":"DESC","property":"/changeLog/createdDateTime"}]} # AppSubscriptionSearchRequest | 

    try:
        # Search Subscriptions
        api_response = api_instance.search_app_subscriptions(app_subscription_search_request)
        print("The response of ApplicationSubscriptionsApi->search_app_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationSubscriptionsApi->search_app_subscriptions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_subscription_search_request** | [**AppSubscriptionSearchRequest**](AppSubscriptionSearchRequest.md)|  | 

### Return type

[**AppSubscriptionSearchResponse**](AppSubscriptionSearchResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_app_subscription_by_uuid**
> AppSubscription update_app_subscription_by_uuid(app_subscription_id, app_subscription_change_operation)

Update Subscription

This API provides capability to update user's Subscription

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.app_subscription import AppSubscription
from equinix.services.fabricv4.models.app_subscription_change_operation import AppSubscriptionChangeOperation
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.ApplicationSubscriptionsApi(api_client)
    app_subscription_id = UUID('20f3ef8e-d670-4236-86fa-bb0038adcfc3') # UUID | App Subscription UUID
    app_subscription_change_operation = [{"op":"add","path":"/source/ipSubnets","value":["192.168.200.0/24"]}] # List[AppSubscriptionChangeOperation] | 

    try:
        # Update Subscription
        api_response = api_instance.update_app_subscription_by_uuid(app_subscription_id, app_subscription_change_operation)
        print("The response of ApplicationSubscriptionsApi->update_app_subscription_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ApplicationSubscriptionsApi->update_app_subscription_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **app_subscription_id** | **UUID**| App Subscription UUID | 
 **app_subscription_change_operation** | [**List[AppSubscriptionChangeOperation]**](AppSubscriptionChangeOperation.md)|  | 

### Return type

[**AppSubscription**](AppSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | App Subscription object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

