# equinix.services.smartviewv2.PowerEventsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_power_alert_configuration**](PowerEventsApi.md#create_power_alert_configuration) | **POST** /dcim/v3/powerEvents/configurations | Create a power alert configuration
[**delete_alert_configuration**](PowerEventsApi.md#delete_alert_configuration) | **DELETE** /dcim/v3/powerEvents/configurations/{alertConfigurationUid} | Delete a power alert configuration
[**get_power_events**](PowerEventsApi.md#get_power_events) | **GET** /dcim/v3/powerEvents/search | Search power events
[**pause_alert_configuration**](PowerEventsApi.md#pause_alert_configuration) | **PUT** /dcim/v3/powerEvents/configurations/{alertConfigurationUid}/pause | Pause a power alert configuration
[**resume_alert_configuration**](PowerEventsApi.md#resume_alert_configuration) | **PUT** /dcim/v3/powerEvents/configurations/{alertConfigurationUid}/resume | Resume a power alert configuration
[**search_alert_configurations**](PowerEventsApi.md#search_alert_configurations) | **GET** /dcim/v3/powerEvents/configurations/search | Search power alert configurations
[**update_power_alert_configuration**](PowerEventsApi.md#update_power_alert_configuration) | **PUT** /dcim/v3/powerEvents/configurations | Update a power alert configuration


# **create_power_alert_configuration**
> CreateAlertConfigurationCommandResponse create_power_alert_configuration(create_alert_configuration_command)

Create a power alert configuration

Creates a new power alert configuration for the specified account and IBX.
The configuration defines the condition (event type and threshold) that triggers
an alert and the list of recipients to be notified via email, SMS or API Subscription.

Assets can be scoped at the CAGE, CABINET, or CIRCUIT level.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.create_alert_configuration_command import CreateAlertConfigurationCommand
from equinix.services.smartviewv2.models.create_alert_configuration_command_response import CreateAlertConfigurationCommandResponse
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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    create_alert_configuration_command = equinix.services.smartviewv2.CreateAlertConfigurationCommand() # CreateAlertConfigurationCommand | Request body for creating a power alert configuration

    try:
        # Create a power alert configuration
        api_response = api_instance.create_power_alert_configuration(create_alert_configuration_command)
        print("The response of PowerEventsApi->create_power_alert_configuration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PowerEventsApi->create_power_alert_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_alert_configuration_command** | [**CreateAlertConfigurationCommand**](CreateAlertConfigurationCommand.md)| Request body for creating a power alert configuration | 

### Return type

[**CreateAlertConfigurationCommandResponse**](CreateAlertConfigurationCommandResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Configuration created successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_alert_configuration**
> delete_alert_configuration(alert_configuration_uid)

Delete a power alert configuration

Permanently deletes a power alert configuration identified by its `alertConfigurationUid`.
Deleted configurations cannot be recovered. Consider pausing a configuration instead
if you want to temporarily stop alerts without losing the configuration.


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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    alert_configuration_uid = '9756a585-c3c1-4648-b2e1-7d8804912098' # str | Unique identifier (UUID) of the power alert configuration to delete

    try:
        # Delete a power alert configuration
        api_instance.delete_alert_configuration(alert_configuration_uid)
    except Exception as e:
        print("Exception when calling PowerEventsApi->delete_alert_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_configuration_uid** | **str**| Unique identifier (UUID) of the power alert configuration to delete | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Configuration deleted successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_power_events**
> PowerEventsPaginatedResponse get_power_events(limit, offset, ibx=ibx, status=status, edge_collected_on=edge_collected_on)

Search power events

This endpoint returns all power events in a paginated way.
Allows narrowing returned results by submitting additional query filters.

Results can be filtered by IBX, status, and collection date. Both `limit` and `offset`
are required to control pagination.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_power_events_status_parameter_inner import GetPowerEventsStatusParameterInner
from equinix.services.smartviewv2.models.power_events_paginated_response import PowerEventsPaginatedResponse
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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    limit = 100 # int | Number of records to retrieve per request
    offset = 0 # int | Record number to start retrieval from (0..N)
    ibx = ['[\"SV5\",\"NY1\"]'] # List[str] | List of IBX codes to filter power events (comma-separated) (optional)
    status = [equinix.services.smartviewv2.GetPowerEventsStatusParameterInner()] # List[GetPowerEventsStatusParameterInner] | List of statuses to filter power events (comma-separated). Possible values - ACTIVE, INACTIVE (optional)
    edge_collected_on = '2024-01-01T00:00:00.000Z' # str | Date filter to retrieve power events collected after a specific date (ISO 8601 format) (optional)

    try:
        # Search power events
        api_response = api_instance.get_power_events(limit, offset, ibx=ibx, status=status, edge_collected_on=edge_collected_on)
        print("The response of PowerEventsApi->get_power_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PowerEventsApi->get_power_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Number of records to retrieve per request | 
 **offset** | **int**| Record number to start retrieval from (0..N) | 
 **ibx** | [**List[str]**](str.md)| List of IBX codes to filter power events (comma-separated) | [optional] 
 **status** | [**List[GetPowerEventsStatusParameterInner]**](GetPowerEventsStatusParameterInner.md)| List of statuses to filter power events (comma-separated). Possible values - ACTIVE, INACTIVE | [optional] 
 **edge_collected_on** | **str**| Date filter to retrieve power events collected after a specific date (ISO 8601 format) | [optional] 

### Return type

[**PowerEventsPaginatedResponse**](PowerEventsPaginatedResponse.md)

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
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pause_alert_configuration**
> pause_alert_configuration(alert_configuration_uid)

Pause a power alert configuration

Pauses an active power alert configuration. When paused, the configuration will not
trigger any new power event alerts until it is resumed. The configuration remains
accessible and can be resumed at any time.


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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    alert_configuration_uid = '9756a585-c3c1-4648-b2e1-7d8804912098' # str | Unique identifier (UUID) of the power alert configuration to pause

    try:
        # Pause a power alert configuration
        api_instance.pause_alert_configuration(alert_configuration_uid)
    except Exception as e:
        print("Exception when calling PowerEventsApi->pause_alert_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_configuration_uid** | **str**| Unique identifier (UUID) of the power alert configuration to pause | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Configuration paused successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resume_alert_configuration**
> resume_alert_configuration(alert_configuration_uid)

Resume a power alert configuration

Resumes a previously paused power alert configuration, returning it to ACTIVE state.
Once resumed, the configuration will begin triggering alerts again when its defined
conditions are met.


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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    alert_configuration_uid = '9756a585-c3c1-4648-b2e1-7d8804912098' # str | Unique identifier (UUID) of the power alert configuration to resume

    try:
        # Resume a power alert configuration
        api_instance.resume_alert_configuration(alert_configuration_uid)
    except Exception as e:
        print("Exception when calling PowerEventsApi->resume_alert_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_configuration_uid** | **str**| Unique identifier (UUID) of the power alert configuration to resume | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Configuration resumed successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not found |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_alert_configurations**
> AlertPaginatedResponse search_alert_configurations(limit, offset, ibx=ibx, state=state)

Search power alert configurations

Returns a paginated list of power alert configurations matching the specified filters.
Results can be filtered by IBX and state. Both `limit` and `offset` are required to control pagination.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.alert_paginated_response import AlertPaginatedResponse
from equinix.services.smartviewv2.models.search_alert_configurations_state_parameter_inner import SearchAlertConfigurationsStateParameterInner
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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    limit = 100 # int | Number of records to retrieve per request
    offset = 0 # int | Record number to start retrieval from (0..N)
    ibx = ['[\"SV5\",\"NY1\"]'] # List[str] | List of IBX codes to filter configurations (comma-separated) (optional)
    state = [equinix.services.smartviewv2.SearchAlertConfigurationsStateParameterInner()] # List[SearchAlertConfigurationsStateParameterInner] | List of states to filter configurations (comma-separated). Possible values - ACTIVE, PAUSED, DELETED (optional)

    try:
        # Search power alert configurations
        api_response = api_instance.search_alert_configurations(limit, offset, ibx=ibx, state=state)
        print("The response of PowerEventsApi->search_alert_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PowerEventsApi->search_alert_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Number of records to retrieve per request | 
 **offset** | **int**| Record number to start retrieval from (0..N) | 
 **ibx** | [**List[str]**](str.md)| List of IBX codes to filter configurations (comma-separated) | [optional] 
 **state** | [**List[SearchAlertConfigurationsStateParameterInner]**](SearchAlertConfigurationsStateParameterInner.md)| List of states to filter configurations (comma-separated). Possible values - ACTIVE, PAUSED, DELETED | [optional] 

### Return type

[**AlertPaginatedResponse**](AlertPaginatedResponse.md)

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
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_power_alert_configuration**
> update_power_alert_configuration(update_alert_configuration_command)

Update a power alert configuration

Updates an existing power alert configuration identified by its `alertConfigurationUid`.
You can update the condition, threshold, recipients, and assets associated with the configuration.
You can also change the state of the configuration to ACTIVE, PAUSED, or DELETED.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.update_alert_configuration_command import UpdateAlertConfigurationCommand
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
    api_instance = equinix.services.smartviewv2.PowerEventsApi(api_client)
    update_alert_configuration_command = equinix.services.smartviewv2.UpdateAlertConfigurationCommand() # UpdateAlertConfigurationCommand | Request body for updating a power alert configuration

    try:
        # Update a power alert configuration
        api_instance.update_power_alert_configuration(update_alert_configuration_command)
    except Exception as e:
        print("Exception when calling PowerEventsApi->update_power_alert_configuration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_alert_configuration_command** | [**UpdateAlertConfigurationCommand**](UpdateAlertConfigurationCommand.md)| Request body for updating a power alert configuration | 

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
**204** | Configuration updated successfully |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

