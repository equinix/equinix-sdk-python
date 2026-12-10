# equinix.services.smartviewv2.StreamingSubscriptionAPIApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_subscription**](StreamingSubscriptionAPIApi.md#create_subscription) | **POST** /smartview/v2/streaming/subscriptions | Create subscription endpoint
[**delete_subscription_by_id**](StreamingSubscriptionAPIApi.md#delete_subscription_by_id) | **DELETE** /smartview/v2/streaming/subscriptions/{id} | Delete subscription
[**get_all_subscriptions**](StreamingSubscriptionAPIApi.md#get_all_subscriptions) | **GET** /smartview/v2/streaming/subscriptions | Retrieve all subscriptions
[**get_certificate**](StreamingSubscriptionAPIApi.md#get_certificate) | **GET** /smartview/v2/streaming/subscriptions/certificate | Get subscription certificate endpoint
[**get_subscription_by_id**](StreamingSubscriptionAPIApi.md#get_subscription_by_id) | **GET** /smartview/v2/streaming/subscriptions/{id} | Retrieve subscription by ID
[**get_subscription_data**](StreamingSubscriptionAPIApi.md#get_subscription_data) | **GET** /smartview/v2/streaming/subscriptionData/{subscriptionId} | Retrieve subscription data via REST
[**update_subscription**](StreamingSubscriptionAPIApi.md#update_subscription) | **PUT** /smartview/v2/streaming/subscriptions/{id} | Update subscription


# **create_subscription**
> create_subscription(subscription_request=subscription_request)

Create subscription endpoint

The endpoint allows users to define and create a new streaming subscription for a given organization.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.subscription_request import SubscriptionRequest
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)
    subscription_request = {"messageType":{"environmental":[{"accountNumber":"116770","ibx":["LD9"],"level":["CAGE"]}]},"channel":{"channelType":"REST","restChannelConfiguration":{}}} # SubscriptionRequest |  (optional)

    try:
        # Create subscription endpoint
        api_instance.create_subscription(subscription_request=subscription_request)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->create_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_request** | [**SubscriptionRequest**](SubscriptionRequest.md)|  | [optional] 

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
**201** | Created |  * Location - Location of created subscription. For Example - /smartview/v2/streaming/subscriptions/607460b4e4a78360425bca56 <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**422** | Unprocessable entity |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_subscription_by_id**
> delete_subscription_by_id(id)

Delete subscription

This endpoint allows users to delete and remove an existing streaming subscription for a given organization.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)
    id = 'id_example' # str | 

    try:
        # Delete subscription
        api_instance.delete_subscription_by_id(id)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->delete_subscription_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_subscriptions**
> List[SubscriptionResponse] get_all_subscriptions()

Retrieve all subscriptions

This endpoint allows users to fetch details for all streaming subscriptions for a given organization.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.subscription_response import SubscriptionResponse
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)

    try:
        # Retrieve all subscriptions
        api_response = api_instance.get_all_subscriptions()
        print("The response of StreamingSubscriptionAPIApi->get_all_subscriptions:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->get_all_subscriptions: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**List[SubscriptionResponse]**](SubscriptionResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_certificate**
> SubscriptionCertificateResponse get_certificate(channel_type)

Get subscription certificate endpoint

The Certificate endpoint allows users to retrieve certificates based on the specified channelType (AWS_IOT_CORE and WEBHOOK)

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_certificate_channel_type_parameter import GetCertificateChannelTypeParameter
from equinix.services.smartviewv2.models.subscription_certificate_response import SubscriptionCertificateResponse
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)
    channel_type = equinix.services.smartviewv2.GetCertificateChannelTypeParameter() # GetCertificateChannelTypeParameter | 

    try:
        # Get subscription certificate endpoint
        api_response = api_instance.get_certificate(channel_type)
        print("The response of StreamingSubscriptionAPIApi->get_certificate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->get_certificate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **channel_type** | [**GetCertificateChannelTypeParameter**](.md)|  | 

### Return type

[**SubscriptionCertificateResponse**](SubscriptionCertificateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_subscription_by_id**
> SubscriptionResponse get_subscription_by_id(id)

Retrieve subscription by ID

This endpoint allows users to fetch details for a given streaming subscription for a given organization.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.subscription_response import SubscriptionResponse
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)
    id = 'id_example' # str | 

    try:
        # Retrieve subscription by ID
        api_response = api_instance.get_subscription_by_id(id)
        print("The response of StreamingSubscriptionAPIApi->get_subscription_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->get_subscription_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 

### Return type

[**SubscriptionResponse**](SubscriptionResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_subscription_data**
> SubscriptionData get_subscription_data(subscription_id, ibxs=ibxs, message_types=message_types, stream_ids=stream_ids, offset=offset, limit=limit)

Retrieve subscription data via REST

This endpoint allows users to obtain API+ near real time data via a simple REST endpoint by employing subscription ID alongside other specified criteria, enabling a comprehensive and targeted approach to data retrieval. Subscription data endpoint works for the REST Channel only.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_subscription_data_message_types_parameter_inner import GetSubscriptionDataMessageTypesParameterInner
from equinix.services.smartviewv2.models.subscription_data import SubscriptionData
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)
    subscription_id = 'subscription_id_example' # str | Subscription ID
    ibxs = ['ibxs_example'] # List[str] | Filter, set of IBXs (optional)
    message_types = [equinix.services.smartviewv2.GetSubscriptionDataMessageTypesParameterInner()] # List[GetSubscriptionDataMessageTypesParameterInner] | Filter, set of message types (optional)
    stream_ids = ['stream_ids_example'] # List[str] | Filter, set of stream IDs (optional)
    offset = 0 # int | Pagination, offset of the first item (optional) (default to 0)
    limit = 250 # int | Pagination, limit of items returned (optional) (default to 250)

    try:
        # Retrieve subscription data via REST
        api_response = api_instance.get_subscription_data(subscription_id, ibxs=ibxs, message_types=message_types, stream_ids=stream_ids, offset=offset, limit=limit)
        print("The response of StreamingSubscriptionAPIApi->get_subscription_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->get_subscription_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**| Subscription ID | 
 **ibxs** | [**List[str]**](str.md)| Filter, set of IBXs | [optional] 
 **message_types** | [**List[GetSubscriptionDataMessageTypesParameterInner]**](GetSubscriptionDataMessageTypesParameterInner.md)| Filter, set of message types | [optional] 
 **stream_ids** | [**List[str]**](str.md)| Filter, set of stream IDs | [optional] 
 **offset** | **int**| Pagination, offset of the first item | [optional] [default to 0]
 **limit** | **int**| Pagination, limit of items returned | [optional] [default to 250]

### Return type

[**SubscriptionData**](SubscriptionData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_subscription**
> update_subscription(id, subscription_request=subscription_request)

Update subscription

This endpoint allows users to modify and update an existing streaming subscription for a given organization. Request payload replaces current subscription.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.subscription_request import SubscriptionRequest
from equinix.services.smartviewv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smartviewv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (token generated from /v1/auth/satoken endpoint): BearerAuth
configuration = equinix.services.smartviewv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.smartviewv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smartviewv2.StreamingSubscriptionAPIApi(api_client)
    id = 'id_example' # str | 
    subscription_request = equinix.services.smartviewv2.SubscriptionRequest() # SubscriptionRequest |  (optional)

    try:
        # Update subscription
        api_instance.update_subscription(id, subscription_request=subscription_request)
    except Exception as e:
        print("Exception when calling StreamingSubscriptionAPIApi->update_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**|  | 
 **subscription_request** | [**SubscriptionRequest**](SubscriptionRequest.md)|  | [optional] 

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
**204** | No Content |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable entity |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

