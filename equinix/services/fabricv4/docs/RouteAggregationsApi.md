# equinix.services.fabricv4.RouteAggregationsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**attach_connection_route_aggregation**](RouteAggregationsApi.md#attach_connection_route_aggregation) | **PUT** /fabric/v4/connections/{connectionId}/routeAggregations/{routeAggregationId} | Attach Aggregation
[**create_route_aggregation**](RouteAggregationsApi.md#create_route_aggregation) | **POST** /fabric/v4/routeAggregations | Create Route Aggregation
[**delete_route_aggregation_by_uuid**](RouteAggregationsApi.md#delete_route_aggregation_by_uuid) | **DELETE** /fabric/v4/routeAggregations/{routeAggregationId} | Delete Aggregation
[**detach_connection_route_aggregation**](RouteAggregationsApi.md#detach_connection_route_aggregation) | **DELETE** /fabric/v4/connections/{connectionId}/routeAggregations/{routeAggregationId} | Detach Aggregation
[**get_connection_route_aggregation_by_uuid**](RouteAggregationsApi.md#get_connection_route_aggregation_by_uuid) | **GET** /fabric/v4/connections/{connectionId}/routeAggregations/{routeAggregationId} | Get Aggregation
[**get_connection_route_aggregations**](RouteAggregationsApi.md#get_connection_route_aggregations) | **GET** /fabric/v4/connections/{connectionId}/routeAggregations | Get Connection Route Aggregations
[**get_route_aggregation_by_uuid**](RouteAggregationsApi.md#get_route_aggregation_by_uuid) | **GET** /fabric/v4/routeAggregations/{routeAggregationId} | Get Aggregation
[**get_route_aggregation_change_by_uuid**](RouteAggregationsApi.md#get_route_aggregation_change_by_uuid) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/changes/{changeId} | Get Change By ID
[**get_route_aggregation_changes**](RouteAggregationsApi.md#get_route_aggregation_changes) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/changes | Get Route Aggregation Changes
[**get_route_aggregation_connections**](RouteAggregationsApi.md#get_route_aggregation_connections) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/connections | Get Route Aggregation Connections
[**patch_route_aggregation_by_uuid**](RouteAggregationsApi.md#patch_route_aggregation_by_uuid) | **PATCH** /fabric/v4/routeAggregations/{routeAggregationId} | Update Route Aggregation
[**search_cloud_router_route_aggregation_attachments**](RouteAggregationsApi.md#search_cloud_router_route_aggregation_attachments) | **POST** /fabric/v4/routers/{routerId}/routeAggregations/search | Search Cloud Router Route Aggregation Attachments
[**search_route_aggregations**](RouteAggregationsApi.md#search_route_aggregations) | **POST** /fabric/v4/routeAggregations/search | Search Route Aggregations


# **attach_connection_route_aggregation**
> ConnectionRouteAggregationData attach_connection_route_aggregation(route_aggregation_id, connection_id)

Attach Aggregation

This API provides capability to attach a Route Aggregation to a Connection

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.connection_route_aggregation_data import ConnectionRouteAggregationData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    connection_id = '557400f8-d360-11e9-bb65-2a2ae2dbcce4' # str | Connection Id

    try:
        # Attach Aggregation
        api_response = api_instance.attach_connection_route_aggregation(route_aggregation_id, connection_id)
        print("The response of RouteAggregationsApi->attach_connection_route_aggregation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->attach_connection_route_aggregation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **connection_id** | **str**| Connection Id | 

### Return type

[**ConnectionRouteAggregationData**](ConnectionRouteAggregationData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_route_aggregation**
> RouteAggregationsData create_route_aggregation(route_aggregations_base)

Create Route Aggregation

This API provides capability to create a Route Aggregation

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregations_base import RouteAggregationsBase
from equinix.services.fabricv4.models.route_aggregations_data import RouteAggregationsData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregations_base = {"type":"BGP_IPv4_PREFIX_AGGREGATION","name":"My-route-aggregation-v4","description":"Test aggregation","project":{"projectId":"dadd3ab6-c0af-430c-8216-43d44f08c1c5"}} # RouteAggregationsBase | 

    try:
        # Create Route Aggregation
        api_response = api_instance.create_route_aggregation(route_aggregations_base)
        print("The response of RouteAggregationsApi->create_route_aggregation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->create_route_aggregation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregations_base** | [**RouteAggregationsBase**](RouteAggregationsBase.md)|  | 

### Return type

[**RouteAggregationsData**](RouteAggregationsData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_route_aggregation_by_uuid**
> RouteAggregationsData delete_route_aggregation_by_uuid(route_aggregation_id)

Delete Aggregation

This API provides capability to delete a Route Aggregation

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregations_data import RouteAggregationsData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id

    try:
        # Delete Aggregation
        api_response = api_instance.delete_route_aggregation_by_uuid(route_aggregation_id)
        print("The response of RouteAggregationsApi->delete_route_aggregation_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->delete_route_aggregation_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 

### Return type

[**RouteAggregationsData**](RouteAggregationsData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **detach_connection_route_aggregation**
> ConnectionRouteAggregationData detach_connection_route_aggregation(route_aggregation_id, connection_id)

Detach Aggregation

This API provides capability to detach a Route Aggregation from a Connection

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.connection_route_aggregation_data import ConnectionRouteAggregationData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    connection_id = '557400f8-d360-11e9-bb65-2a2ae2dbcce4' # str | Connection Id

    try:
        # Detach Aggregation
        api_response = api_instance.detach_connection_route_aggregation(route_aggregation_id, connection_id)
        print("The response of RouteAggregationsApi->detach_connection_route_aggregation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->detach_connection_route_aggregation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **connection_id** | **str**| Connection Id | 

### Return type

[**ConnectionRouteAggregationData**](ConnectionRouteAggregationData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_connection_route_aggregation_by_uuid**
> ConnectionRouteAggregationData get_connection_route_aggregation_by_uuid(route_aggregation_id, connection_id)

Get Aggregation

This API provides capability to view a specific Route Aggregation attached to a Connection

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.connection_route_aggregation_data import ConnectionRouteAggregationData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    connection_id = '557400f8-d360-11e9-bb65-2a2ae2dbcce4' # str | Connection Id

    try:
        # Get Aggregation
        api_response = api_instance.get_connection_route_aggregation_by_uuid(route_aggregation_id, connection_id)
        print("The response of RouteAggregationsApi->get_connection_route_aggregation_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->get_connection_route_aggregation_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **connection_id** | **str**| Connection Id | 

### Return type

[**ConnectionRouteAggregationData**](ConnectionRouteAggregationData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_connection_route_aggregations**
> GetAllConnectionRouteAggregationsResponse get_connection_route_aggregations(connection_id)

Get Connection Route Aggregations

This API provides capability to view all Route Aggregations attached to a Connection

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.get_all_connection_route_aggregations_response import GetAllConnectionRouteAggregationsResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    connection_id = '557400f8-d360-11e9-bb65-2a2ae2dbcce4' # str | Connection Id

    try:
        # Get Connection Route Aggregations
        api_response = api_instance.get_connection_route_aggregations(connection_id)
        print("The response of RouteAggregationsApi->get_connection_route_aggregations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->get_connection_route_aggregations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | **str**| Connection Id | 

### Return type

[**GetAllConnectionRouteAggregationsResponse**](GetAllConnectionRouteAggregationsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_route_aggregation_by_uuid**
> RouteAggregationsData get_route_aggregation_by_uuid(route_aggregation_id)

Get Aggregation

This API provides capability to view a Route Aggregation by UUID

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregations_data import RouteAggregationsData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id

    try:
        # Get Aggregation
        api_response = api_instance.get_route_aggregation_by_uuid(route_aggregation_id)
        print("The response of RouteAggregationsApi->get_route_aggregation_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->get_route_aggregation_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 

### Return type

[**RouteAggregationsData**](RouteAggregationsData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_route_aggregation_change_by_uuid**
> RouteAggregationChangeData get_route_aggregation_change_by_uuid(route_aggregation_id, change_id)

Get Change By ID

This API provides capability to retrieve a specific Route Aggregation's Changes

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_change_data import RouteAggregationChangeData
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    change_id = UUID('6d500177-9404-41f2-99e8-2bf1a84d8db5') # UUID | Routing Protocol Change UUID

    try:
        # Get Change By ID
        api_response = api_instance.get_route_aggregation_change_by_uuid(route_aggregation_id, change_id)
        print("The response of RouteAggregationsApi->get_route_aggregation_change_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->get_route_aggregation_change_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **change_id** | **UUID**| Routing Protocol Change UUID | 

### Return type

[**RouteAggregationChangeData**](RouteAggregationChangeData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Fabric Route Aggregation Change object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_route_aggregation_changes**
> RouteAggregationChangeDataResponse get_route_aggregation_changes(route_aggregation_id, offset=offset, limit=limit)

Get Route Aggregation Changes

This API provides capability to retrieve all of a Route Aggregation's Changes

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_change_data_response import RouteAggregationChangeDataResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Route Aggregation Changes
        api_response = api_instance.get_route_aggregation_changes(route_aggregation_id, offset=offset, limit=limit)
        print("The response of RouteAggregationsApi->get_route_aggregation_changes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->get_route_aggregation_changes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**RouteAggregationChangeDataResponse**](RouteAggregationChangeDataResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Fabric Route Aggregation Change object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_route_aggregation_connections**
> GetRouteAggregationGetConnectionsResponse get_route_aggregation_connections(route_aggregation_id)

Get Route Aggregation Connections

This API provides capability to view all Connections using the Route Aggregation

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.get_route_aggregation_get_connections_response import GetRouteAggregationGetConnectionsResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id

    try:
        # Get Route Aggregation Connections
        api_response = api_instance.get_route_aggregation_connections(route_aggregation_id)
        print("The response of RouteAggregationsApi->get_route_aggregation_connections:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->get_route_aggregation_connections: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 

### Return type

[**GetRouteAggregationGetConnectionsResponse**](GetRouteAggregationGetConnectionsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_route_aggregation_by_uuid**
> RouteAggregationsData patch_route_aggregation_by_uuid(route_aggregation_id, route_aggregations_patch_request_item)

Update Route Aggregation

This API provides capability to partially update a Route Aggregation

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregations_data import RouteAggregationsData
from equinix.services.fabricv4.models.route_aggregations_patch_request_item import RouteAggregationsPatchRequestItem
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregations_patch_request_item = [{"op":"replace","path":"/name","value":"My-route-aggregation-v4-updated"}] # List[RouteAggregationsPatchRequestItem] | 

    try:
        # Update Route Aggregation
        api_response = api_instance.patch_route_aggregation_by_uuid(route_aggregation_id, route_aggregations_patch_request_item)
        print("The response of RouteAggregationsApi->patch_route_aggregation_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->patch_route_aggregation_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregations_patch_request_item** | [**List[RouteAggregationsPatchRequestItem]**](RouteAggregationsPatchRequestItem.md)|  | 

### Return type

[**RouteAggregationsData**](RouteAggregationsData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json, application/json-patch+json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_cloud_router_route_aggregation_attachments**
> CloudRouterRouteAggregationsSearchResponse search_cloud_router_route_aggregation_attachments(router_id, cloud_router_route_aggregations_search_base)

Search Cloud Router Route Aggregation Attachments

This API provides capability to search route aggregation attachments for a given cloud router <font color="red"> <sup color='red'>Beta</sup></font>

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.cloud_router_route_aggregations_search_base import CloudRouterRouteAggregationsSearchBase
from equinix.services.fabricv4.models.cloud_router_route_aggregations_search_response import CloudRouterRouteAggregationsSearchResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    router_id = UUID('557400f8-d360-11e9-bb65-2a2ae2dbcce4') # UUID | Cloud Router UUID
    cloud_router_route_aggregations_search_base = {"filter":{"and":[{"property":"/type","operator":"=","values":["BGP_IPv4_PREFIX_AGGREGATION"]},{"property":"/attachmentStatus","operator":"=","values":["ATTACHED"]}]},"pagination":{"limit":25,"offset":0},"sort":[{"property":"/changeLog/updatedDateTime","direction":"DESC"}]} # CloudRouterRouteAggregationsSearchBase | 

    try:
        # Search Cloud Router Route Aggregation Attachments
        api_response = api_instance.search_cloud_router_route_aggregation_attachments(router_id, cloud_router_route_aggregations_search_base)
        print("The response of RouteAggregationsApi->search_cloud_router_route_aggregation_attachments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->search_cloud_router_route_aggregation_attachments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **router_id** | **UUID**| Cloud Router UUID | 
 **cloud_router_route_aggregations_search_base** | [**CloudRouterRouteAggregationsSearchBase**](CloudRouterRouteAggregationsSearchBase.md)|  | 

### Return type

[**CloudRouterRouteAggregationsSearchResponse**](CloudRouterRouteAggregationsSearchResponse.md)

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
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_route_aggregations**
> RouteAggregationsSearchResponse search_route_aggregations(route_aggregations_search_request)

Search Route Aggregations

This API provides capability to search Route Aggregations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregations_search_request import RouteAggregationsSearchRequest
from equinix.services.fabricv4.models.route_aggregations_search_response import RouteAggregationsSearchResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationsApi(api_client)
    route_aggregations_search_request = {"filter":{"and":[{"property":"/type","operator":"=","values":["BGP_IPv4_PREFIX_AGGREGATION"]},{"property":"/state","operator":"IN","values":["PROVISIONED","DEPROVISIONING"]}]},"pagination":{"offset":0,"limit":20},"sort":[{"property":"/changeLog/updatedDateTime","direction":"DESC"}]} # RouteAggregationsSearchRequest | 

    try:
        # Search Route Aggregations
        api_response = api_instance.search_route_aggregations(route_aggregations_search_request)
        print("The response of RouteAggregationsApi->search_route_aggregations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationsApi->search_route_aggregations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregations_search_request** | [**RouteAggregationsSearchRequest**](RouteAggregationsSearchRequest.md)|  | 

### Return type

[**RouteAggregationsSearchResponse**](RouteAggregationsSearchResponse.md)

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
**404** | Route Aggregation ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

