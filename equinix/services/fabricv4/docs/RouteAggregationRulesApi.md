# equinix.services.fabricv4.RouteAggregationRulesApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_route_aggregation_rule**](RouteAggregationRulesApi.md#create_route_aggregation_rule) | **POST** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules | Create Route Aggregation Rule
[**create_route_aggregation_rules_in_bulk**](RouteAggregationRulesApi.md#create_route_aggregation_rules_in_bulk) | **POST** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/bulk | Bulk Create Route Aggregation Rules
[**delete_route_aggregation_rule_by_uuid**](RouteAggregationRulesApi.md#delete_route_aggregation_rule_by_uuid) | **DELETE** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/{routeAggregationRuleId} | Delete Route Aggregation Rule
[**get_route_aggregation_rule_by_uuid**](RouteAggregationRulesApi.md#get_route_aggregation_rule_by_uuid) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/{routeAggregationRuleId} | Get Route Aggregation Rule by ID
[**get_route_aggregation_rule_change_by_uuid**](RouteAggregationRulesApi.md#get_route_aggregation_rule_change_by_uuid) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/{routeAggregationRuleId}/changes/{changeId} | Get Change By ID
[**get_route_aggregation_rule_changes**](RouteAggregationRulesApi.md#get_route_aggregation_rule_changes) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/{routeAggregationRuleId}/changes | Get Route Aggregation Rule Changes
[**get_route_aggregation_rules**](RouteAggregationRulesApi.md#get_route_aggregation_rules) | **GET** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules | Get Route Aggregation Rules
[**patch_route_aggregation_rule_by_uuid**](RouteAggregationRulesApi.md#patch_route_aggregation_rule_by_uuid) | **PATCH** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/{routeAggregationRuleId} | Update Route Aggregation Rule
[**replace_route_aggregation_rule_by_uuid**](RouteAggregationRulesApi.md#replace_route_aggregation_rule_by_uuid) | **PUT** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/{routeAggregationRuleId} | Replace Route Aggregation Rule
[**search_route_aggregation_rules**](RouteAggregationRulesApi.md#search_route_aggregation_rules) | **POST** /fabric/v4/routeAggregations/{routeAggregationId}/routeAggregationRules/search | Search Route Aggregation Rules


# **create_route_aggregation_rule**
> RouteAggregationRulesData create_route_aggregation_rule(route_aggregation_id, route_aggregation_rules_base)

Create Route Aggregation Rule

This API provides capability to create a Route Aggregation Rule

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_base import RouteAggregationRulesBase
from equinix.services.fabricv4.models.route_aggregation_rules_data import RouteAggregationRulesData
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rules_base = {"name":"Private-subnet-aggregation","description":"Test rule","prefix":"192.168.0.0/24"} # RouteAggregationRulesBase | 

    try:
        # Create Route Aggregation Rule
        api_response = api_instance.create_route_aggregation_rule(route_aggregation_id, route_aggregation_rules_base)
        print("The response of RouteAggregationRulesApi->create_route_aggregation_rule:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->create_route_aggregation_rule: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rules_base** | [**RouteAggregationRulesBase**](RouteAggregationRulesBase.md)|  | 

### Return type

[**RouteAggregationRulesData**](RouteAggregationRulesData.md)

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
**404** | Route Aggregation Rule ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_route_aggregation_rules_in_bulk**
> GetRouteAggregationRulesResponse create_route_aggregation_rules_in_bulk(route_aggregation_id, route_aggregation_rules_post_request)

Bulk Create Route Aggregation Rules

This API provides capability to create bulk route aggregation rules

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.get_route_aggregation_rules_response import GetRouteAggregationRulesResponse
from equinix.services.fabricv4.models.route_aggregation_rules_post_request import RouteAggregationRulesPostRequest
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rules_post_request = equinix.services.fabricv4.RouteAggregationRulesPostRequest() # RouteAggregationRulesPostRequest | 

    try:
        # Bulk Create Route Aggregation Rules
        api_response = api_instance.create_route_aggregation_rules_in_bulk(route_aggregation_id, route_aggregation_rules_post_request)
        print("The response of RouteAggregationRulesApi->create_route_aggregation_rules_in_bulk:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->create_route_aggregation_rules_in_bulk: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rules_post_request** | [**RouteAggregationRulesPostRequest**](RouteAggregationRulesPostRequest.md)|  | 

### Return type

[**GetRouteAggregationRulesResponse**](GetRouteAggregationRulesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful operation |  -  |
**400** | Resource not found |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_route_aggregation_rule_by_uuid**
> RouteAggregationRulesData delete_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id)

Delete Route Aggregation Rule

This API provides capability to delete a Route aggregation Rule

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_data import RouteAggregationRulesData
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rule_id = '65b025ef-022b-4180-85cf-82cfc1ab655b' # str | Route Aggregation Rules Id

    try:
        # Delete Route Aggregation Rule
        api_response = api_instance.delete_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id)
        print("The response of RouteAggregationRulesApi->delete_route_aggregation_rule_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->delete_route_aggregation_rule_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rule_id** | **str**| Route Aggregation Rules Id | 

### Return type

[**RouteAggregationRulesData**](RouteAggregationRulesData.md)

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

# **get_route_aggregation_rule_by_uuid**
> RouteAggregationRulesData get_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id)

Get Route Aggregation Rule by ID

This API provides capability to view a Route Aggregation Rule by UUID

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_data import RouteAggregationRulesData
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rule_id = '65b025ef-022b-4180-85cf-82cfc1ab655b' # str | Route Aggregation Rules Id

    try:
        # Get Route Aggregation Rule by ID
        api_response = api_instance.get_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id)
        print("The response of RouteAggregationRulesApi->get_route_aggregation_rule_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->get_route_aggregation_rule_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rule_id** | **str**| Route Aggregation Rules Id | 

### Return type

[**RouteAggregationRulesData**](RouteAggregationRulesData.md)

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

# **get_route_aggregation_rule_change_by_uuid**
> RouteAggregationRulesChangeData get_route_aggregation_rule_change_by_uuid(route_aggregation_id, route_aggregation_rule_id, change_id)

Get Change By ID

This API provides capability to retrieve a specific Route Aggregation Rule's Changes

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_change_data import RouteAggregationRulesChangeData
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rule_id = '65b025ef-022b-4180-85cf-82cfc1ab655b' # str | Route Aggregation Rules Id
    change_id = UUID('6d500177-9404-41f2-99e8-2bf1a84d8db5') # UUID | Route Aggregation Rule Change UUID

    try:
        # Get Change By ID
        api_response = api_instance.get_route_aggregation_rule_change_by_uuid(route_aggregation_id, route_aggregation_rule_id, change_id)
        print("The response of RouteAggregationRulesApi->get_route_aggregation_rule_change_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->get_route_aggregation_rule_change_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rule_id** | **str**| Route Aggregation Rules Id | 
 **change_id** | **UUID**| Route Aggregation Rule Change UUID | 

### Return type

[**RouteAggregationRulesChangeData**](RouteAggregationRulesChangeData.md)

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

# **get_route_aggregation_rule_changes**
> RouteAggregationRulesChangeDataResponse get_route_aggregation_rule_changes(route_aggregation_id, route_aggregation_rule_id, offset=offset, limit=limit)

Get Route Aggregation Rule Changes

This API provides capability to retrieve all of a Route Aggregation Rule's Changes

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_change_data_response import RouteAggregationRulesChangeDataResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rule_id = '65b025ef-022b-4180-85cf-82cfc1ab655b' # str | Route Aggregation Rules Id
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Route Aggregation Rule Changes
        api_response = api_instance.get_route_aggregation_rule_changes(route_aggregation_id, route_aggregation_rule_id, offset=offset, limit=limit)
        print("The response of RouteAggregationRulesApi->get_route_aggregation_rule_changes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->get_route_aggregation_rule_changes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rule_id** | **str**| Route Aggregation Rules Id | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**RouteAggregationRulesChangeDataResponse**](RouteAggregationRulesChangeDataResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Fabric Route Aggregation Rule Change object |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation ID Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_route_aggregation_rules**
> GetRouteAggregationRulesResponse get_route_aggregation_rules(route_aggregation_id, offset=offset, limit=limit)

Get Route Aggregation Rules

This API provides capability to get all Route Aggregations Rules for Fabric

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.get_route_aggregation_rules_response import GetRouteAggregationRulesResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Route Aggregation Rules
        api_response = api_instance.get_route_aggregation_rules(route_aggregation_id, offset=offset, limit=limit)
        print("The response of RouteAggregationRulesApi->get_route_aggregation_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->get_route_aggregation_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**GetRouteAggregationRulesResponse**](GetRouteAggregationRulesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Resource not found |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Route Aggregation Rule ID Not Found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_route_aggregation_rule_by_uuid**
> RouteAggregationRulesData patch_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id, route_aggregation_rules_patch_request_item)

Update Route Aggregation Rule

This API provides capability to partially update a Route Aggregation Rule

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_data import RouteAggregationRulesData
from equinix.services.fabricv4.models.route_aggregation_rules_patch_request_item import RouteAggregationRulesPatchRequestItem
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rule_id = '65b025ef-022b-4180-85cf-82cfc1ab655b' # str | Route Aggregation Rules Id
    route_aggregation_rules_patch_request_item = [{"op":"replace","path":"/name","value":"test-route-aggregation-name-patch"}] # List[RouteAggregationRulesPatchRequestItem] | 

    try:
        # Update Route Aggregation Rule
        api_response = api_instance.patch_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id, route_aggregation_rules_patch_request_item)
        print("The response of RouteAggregationRulesApi->patch_route_aggregation_rule_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->patch_route_aggregation_rule_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rule_id** | **str**| Route Aggregation Rules Id | 
 **route_aggregation_rules_patch_request_item** | [**List[RouteAggregationRulesPatchRequestItem]**](RouteAggregationRulesPatchRequestItem.md)|  | 

### Return type

[**RouteAggregationRulesData**](RouteAggregationRulesData.md)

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

# **replace_route_aggregation_rule_by_uuid**
> RouteAggregationRulesData replace_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id, route_aggregation_rules_base)

Replace Route Aggregation Rule

This API provides capability to replace a Route Aggregation Rule completely

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_base import RouteAggregationRulesBase
from equinix.services.fabricv4.models.route_aggregation_rules_data import RouteAggregationRulesData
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rule_id = '65b025ef-022b-4180-85cf-82cfc1ab655b' # str | Route Aggregation Rules Id
    route_aggregation_rules_base = {"name":"Private-subnet-aggregation-update","description":"Test rule","prefix":"192.168.0.0/24"} # RouteAggregationRulesBase | 

    try:
        # Replace Route Aggregation Rule
        api_response = api_instance.replace_route_aggregation_rule_by_uuid(route_aggregation_id, route_aggregation_rule_id, route_aggregation_rules_base)
        print("The response of RouteAggregationRulesApi->replace_route_aggregation_rule_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->replace_route_aggregation_rule_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rule_id** | **str**| Route Aggregation Rules Id | 
 **route_aggregation_rules_base** | [**RouteAggregationRulesBase**](RouteAggregationRulesBase.md)|  | 

### Return type

[**RouteAggregationRulesData**](RouteAggregationRulesData.md)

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

# **search_route_aggregation_rules**
> RouteAggregationRulesSearchResponse search_route_aggregation_rules(route_aggregation_id, route_aggregation_rules_search_request)

Search Route Aggregation Rules

This API provides capability to search Route Aggregation Rules

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.route_aggregation_rules_search_request import RouteAggregationRulesSearchRequest
from equinix.services.fabricv4.models.route_aggregation_rules_search_response import RouteAggregationRulesSearchResponse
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
    api_instance = equinix.services.fabricv4.RouteAggregationRulesApi(api_client)
    route_aggregation_id = '695a8471-6595-4ac6-a2f4-b3d96ed3a59d' # str | Route Aggregations Id
    route_aggregation_rules_search_request = {"filter":{"and":[{"property":"/type","operator":"=","values":["BGP_IPv4_PREFIX_AGGREGATION_RULE"]},{"property":"/state","operator":"=","values":["PROVISIONED"]},{"or":[{"property":"/name","operator":"LIKE","values":["%Demo%"]},{"property":"/name","operator":"LIKE","values":["%Production%"]}]},{"or":[{"property":"/prefix","operator":"=","values":["192.168.2.0/24"]}]}]},"pagination":{"offset":0,"limit":20},"sort":[{"property":"/changeLog/updatedDateTime","direction":"DESC"}]} # RouteAggregationRulesSearchRequest | 

    try:
        # Search Route Aggregation Rules
        api_response = api_instance.search_route_aggregation_rules(route_aggregation_id, route_aggregation_rules_search_request)
        print("The response of RouteAggregationRulesApi->search_route_aggregation_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RouteAggregationRulesApi->search_route_aggregation_rules: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **route_aggregation_id** | **str**| Route Aggregations Id | 
 **route_aggregation_rules_search_request** | [**RouteAggregationRulesSearchRequest**](RouteAggregationRulesSearchRequest.md)|  | 

### Return type

[**RouteAggregationRulesSearchResponse**](RouteAggregationRulesSearchResponse.md)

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
**404** | Route Aggregation Rule ID Not Found |  -  |
**415** | Unsupported Media Type |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

