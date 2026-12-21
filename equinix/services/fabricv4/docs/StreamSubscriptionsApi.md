# equinix.services.fabricv4.StreamSubscriptionsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_stream_subscriptions**](StreamSubscriptionsApi.md#create_stream_subscriptions) | **POST** /fabric/v4/streams/{streamId}/subscriptions | Create Subscription
[**delete_stream_subscription_by_uuid**](StreamSubscriptionsApi.md#delete_stream_subscription_by_uuid) | **DELETE** /fabric/v4/streams/{streamId}/subscriptions/{subscriptionId} | Delete Subscription
[**get_stream_subscription_by_uuid**](StreamSubscriptionsApi.md#get_stream_subscription_by_uuid) | **GET** /fabric/v4/streams/{streamId}/subscriptions/{subscriptionId} | Get Subscription
[**get_stream_subscriptions**](StreamSubscriptionsApi.md#get_stream_subscriptions) | **GET** /fabric/v4/streams/{streamId}/subscriptions | Get Subscriptions
[**search_stream_subscriptions**](StreamSubscriptionsApi.md#search_stream_subscriptions) | **POST** /fabric/v4/streamSubscriptions/search | Search Stream Subscriptions
[**update_stream_subscription_by_uuid**](StreamSubscriptionsApi.md#update_stream_subscription_by_uuid) | **PUT** /fabric/v4/streams/{streamId}/subscriptions/{subscriptionId} | Update Subscription


# **create_stream_subscriptions**
> StreamSubscription create_stream_subscriptions(stream_id, stream_subscription_post_request)

Create Subscription

This API provides capability to create user's Stream Subscriptions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.stream_subscription import StreamSubscription
from equinix.services.fabricv4.models.stream_subscription_post_request import StreamSubscriptionPostRequest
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
    api_instance = equinix.services.fabricv4.StreamSubscriptionsApi(api_client)
    stream_id = UUID('657400f8-d360-11e9-bb65-2a2ae2dbcce5') # UUID | Stream UUID
    stream_subscription_post_request = {"type":"STREAM_SUBSCRIPTION","name":"splunk1","description":"subscription-1","enabled":true,"sink":{"uri":"https://http-inputs-<host>.splunkcloud.com:<port>/services/collector/event","type":"SPLUNK_HEC","credential":{"type":"ACCESS_TOKEN","accessToken":"Splunk <my-access-token>"},"settings":{"source":"Equinix","eventIndex":"idx-hec-event","metricIndex":"idx-hec-metric"}}} # StreamSubscriptionPostRequest | 

    try:
        # Create Subscription
        api_response = api_instance.create_stream_subscriptions(stream_id, stream_subscription_post_request)
        print("The response of StreamSubscriptionsApi->create_stream_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamSubscriptionsApi->create_stream_subscriptions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stream_id** | **UUID**| Stream UUID | 
 **stream_subscription_post_request** | [**StreamSubscriptionPostRequest**](StreamSubscriptionPostRequest.md)|  | 

### Return type

[**StreamSubscription**](StreamSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Stream Subscription object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_stream_subscription_by_uuid**
> StreamSubscription delete_stream_subscription_by_uuid(stream_id, subscription_id)

Delete Subscription

This API provides capability to delete user's Stream Subscriptions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.stream_subscription import StreamSubscription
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
    api_instance = equinix.services.fabricv4.StreamSubscriptionsApi(api_client)
    stream_id = UUID('657400f8-d360-11e9-bb65-2a2ae2dbcce5') # UUID | Stream UUID
    subscription_id = UUID('557400f8-d360-11e9-bb65-2a2ae2dbcce4') # UUID | Stream Subscription UUID

    try:
        # Delete Subscription
        api_response = api_instance.delete_stream_subscription_by_uuid(stream_id, subscription_id)
        print("The response of StreamSubscriptionsApi->delete_stream_subscription_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamSubscriptionsApi->delete_stream_subscription_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stream_id** | **UUID**| Stream UUID | 
 **subscription_id** | **UUID**| Stream Subscription UUID | 

### Return type

[**StreamSubscription**](StreamSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Stream Subscription object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_stream_subscription_by_uuid**
> StreamSubscription get_stream_subscription_by_uuid(stream_id, subscription_id)

Get Subscription

This API provides capability to delete user's get Stream Subscriptions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.stream_subscription import StreamSubscription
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
    api_instance = equinix.services.fabricv4.StreamSubscriptionsApi(api_client)
    stream_id = UUID('657400f8-d360-11e9-bb65-2a2ae2dbcce5') # UUID | Stream UUID
    subscription_id = UUID('557400f8-d360-11e9-bb65-2a2ae2dbcce4') # UUID | Stream Subscription UUID

    try:
        # Get Subscription
        api_response = api_instance.get_stream_subscription_by_uuid(stream_id, subscription_id)
        print("The response of StreamSubscriptionsApi->get_stream_subscription_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamSubscriptionsApi->get_stream_subscription_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stream_id** | **UUID**| Stream UUID | 
 **subscription_id** | **UUID**| Stream Subscription UUID | 

### Return type

[**StreamSubscription**](StreamSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Stream Subscription object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_stream_subscriptions**
> GetAllStreamSubscriptionResponse get_stream_subscriptions(stream_id, offset=offset, limit=limit)

Get Subscriptions

This API provides capability to retrieve stream subscriptions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.get_all_stream_subscription_response import GetAllStreamSubscriptionResponse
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
    api_instance = equinix.services.fabricv4.StreamSubscriptionsApi(api_client)
    stream_id = UUID('657400f8-d360-11e9-bb65-2a2ae2dbcce5') # UUID | Stream UUID
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Subscriptions
        api_response = api_instance.get_stream_subscriptions(stream_id, offset=offset, limit=limit)
        print("The response of StreamSubscriptionsApi->get_stream_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamSubscriptionsApi->get_stream_subscriptions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stream_id** | **UUID**| Stream UUID | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**GetAllStreamSubscriptionResponse**](GetAllStreamSubscriptionResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_stream_subscriptions**
> SearchStreamSubscriptionResponse search_stream_subscriptions(stream_subscription_search_request)

Search Stream Subscriptions

This API provides capability to search stream subscriptions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.search_stream_subscription_response import SearchStreamSubscriptionResponse
from equinix.services.fabricv4.models.stream_subscription_search_request import StreamSubscriptionSearchRequest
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
    api_instance = equinix.services.fabricv4.StreamSubscriptionsApi(api_client)
    stream_subscription_search_request = {"filter":{"and":[{"property":"/streamUuid","operator":"=","values":["12f4d4a1-c7cb-4def-9f77-5ce93c19d999"]},{"or":[{"property":"/uuid","operator":"=","values":["8ac8ecfe-c7cb-4def-9f77-5ce93c19d83d"]},{"property":"/name","operator":"ILIKE","values":["demo%"]}]}]},"sort":[{"direction":"DESC","property":"/changeLog/createdDateTime"}],"pagination":{"offset":0,"limit":20}} # StreamSubscriptionSearchRequest | 

    try:
        # Search Stream Subscriptions
        api_response = api_instance.search_stream_subscriptions(stream_subscription_search_request)
        print("The response of StreamSubscriptionsApi->search_stream_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamSubscriptionsApi->search_stream_subscriptions: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stream_subscription_search_request** | [**StreamSubscriptionSearchRequest**](StreamSubscriptionSearchRequest.md)|  | 

### Return type

[**SearchStreamSubscriptionResponse**](SearchStreamSubscriptionResponse.md)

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
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_stream_subscription_by_uuid**
> StreamSubscription update_stream_subscription_by_uuid(stream_id, subscription_id, stream_subscription_put_request)

Update Subscription

This API provides capability to update user's Stream Subscriptions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.stream_subscription import StreamSubscription
from equinix.services.fabricv4.models.stream_subscription_put_request import StreamSubscriptionPutRequest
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
    api_instance = equinix.services.fabricv4.StreamSubscriptionsApi(api_client)
    stream_id = UUID('657400f8-d360-11e9-bb65-2a2ae2dbcce5') # UUID | Stream UUID
    subscription_id = UUID('557400f8-d360-11e9-bb65-2a2ae2dbcce4') # UUID | Stream Subscription UUID
    stream_subscription_put_request = {"type":"STREAM_SUBSCRIPTION","name":"splunk1","description":"subscription 1","enabled":true,"metricSelector":{"include":["equinix.fabric.connection.*"]},"eventSelector":{"include":["equinix.fabric.connection.*"]},"sink":{"uri":"https://xxxxxx","type":"SPLUNK_HEC","credential":{"type":"ACCESS_TOKEN","accessToken":"my-access-token"},"settings":{"source":"Equinix","eventIndex":"idx-hec-event","metricIndex":"idx-hec-metric"},"batchEnabled":false,"batchSizeMax":50,"batchWaitTimeMax":5}} # StreamSubscriptionPutRequest | 

    try:
        # Update Subscription
        api_response = api_instance.update_stream_subscription_by_uuid(stream_id, subscription_id, stream_subscription_put_request)
        print("The response of StreamSubscriptionsApi->update_stream_subscription_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamSubscriptionsApi->update_stream_subscription_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stream_id** | **UUID**| Stream UUID | 
 **subscription_id** | **UUID**| Stream Subscription UUID | 
 **stream_subscription_put_request** | [**StreamSubscriptionPutRequest**](StreamSubscriptionPutRequest.md)|  | 

### Return type

[**StreamSubscription**](StreamSubscription.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Stream Subscription object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

