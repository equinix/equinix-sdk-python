# equinix.services.fabricv4.ServiceProfilesApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_service_profile**](ServiceProfilesApi.md#create_service_profile) | **POST** /fabric/v4/serviceProfiles | Create Service Profile
[**create_service_profile_action**](ServiceProfilesApi.md#create_service_profile_action) | **POST** /fabric/v4/serviceProfiles/{serviceProfileId}/actions | Create Service Profile Action
[**delete_service_profile_by_uuid**](ServiceProfilesApi.md#delete_service_profile_by_uuid) | **DELETE** /fabric/v4/serviceProfiles/{serviceProfileId} | Delete Service Profile
[**get_service_profile_by_uuid**](ServiceProfilesApi.md#get_service_profile_by_uuid) | **GET** /fabric/v4/serviceProfiles/{serviceProfileId} | Get Service Profile
[**get_service_profile_environments_by_uuid**](ServiceProfilesApi.md#get_service_profile_environments_by_uuid) | **GET** /fabric/v4/serviceProfiles/{serviceProfileId}/environments | Get Service Profile Environments
[**get_service_profile_metros_by_uuid**](ServiceProfilesApi.md#get_service_profile_metros_by_uuid) | **GET** /fabric/v4/serviceProfiles/{serviceProfileId}/metros | Get Service Profile Metros
[**list_service_profiles**](ServiceProfilesApi.md#list_service_profiles) | **GET** /fabric/v4/serviceProfiles | List Service Profiles
[**put_service_profile_by_uuid**](ServiceProfilesApi.md#put_service_profile_by_uuid) | **PUT** /fabric/v4/serviceProfiles/{serviceProfileId} | Replace Service Profile
[**search_service_profiles**](ServiceProfilesApi.md#search_service_profiles) | **POST** /fabric/v4/serviceProfiles/search | Search Service Profiles
[**service_profile_environment_action**](ServiceProfilesApi.md#service_profile_environment_action) | **POST** /fabric/v4/serviceProfiles/{serviceProfileId}/environments/{environmentId}/actions | Create Service Profile Environment Action
[**update_service_profile_by_uuid**](ServiceProfilesApi.md#update_service_profile_by_uuid) | **PATCH** /fabric/v4/serviceProfiles/{serviceProfileId} | Update Service Profile


# **create_service_profile**
> ServiceProfile create_service_profile(service_profile_request)

Create Service Profile

Create Service Profile creates Equinix Fabric™ Service Profile

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.service_profile import ServiceProfile
from equinix.services.fabricv4.models.service_profile_request import ServiceProfileRequest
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_request = {"name":"Service Profile 1","description":"Sample_description","type":"L2_PROFILE","notifications":[{"emails":["someone@sample.com"],"type":"BANDWIDTH_ALERT"}],"visibility":"PUBLIC","allowedEmails":["test@equinix.com","testagain@equinix.com"],"ports":[{"uuid":"c791f8cb-5cc9-cc90-8ce0-306a5c00a4ee","type":"XF_PORT","location":{"metroCode":"SY"}}],"marketingInfo":{"promotion":true},"accessPointTypeConfigs":[{"type":"COLO","connectionRedundancyRequired":false,"selectiveRedundancy":false,"allowBandwidthAutoApproval":false,"allowRemoteConnections":true,"connectionLabel":"Service Profile 1","enableAutoGenerateServiceKey":false,"bandwidthAlertThreshold":10,"allowCustomBandwidth":true,"apiConfig":{"apiAvailable":false,"equinixManagedVlan":false,"bandwidthFromApi":false,"integrationId":null,"equinixManagedPort":false},"authenticationKey":{"required":false,"label":"Service Key","description":"XYZ"},"supportedBandwidths":[100,500]}]} # ServiceProfileRequest | 

    try:
        # Create Service Profile
        api_response = api_instance.create_service_profile(service_profile_request)
        print("The response of ServiceProfilesApi->create_service_profile:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->create_service_profile: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_request** | [**ServiceProfileRequest**](ServiceProfileRequest.md)|  | 

### Return type

[**ServiceProfile**](ServiceProfile.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Create operation |  * ETag -  <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_service_profile_action**
> ServiceProfileActionResponse create_service_profile_action(service_profile_id, service_profile_action_request)

Create Service Profile Action

This API provides capability to accept/reject service profile update requests

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.service_profile_action_request import ServiceProfileActionRequest
from equinix.services.fabricv4.models.service_profile_action_response import ServiceProfileActionResponse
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    service_profile_action_request = {"type":"PROFILE_UPDATE_ACCEPTANCE","description":"Approved to migrate to public"} # ServiceProfileActionRequest | 

    try:
        # Create Service Profile Action
        api_response = api_instance.create_service_profile_action(service_profile_id, service_profile_action_request)
        print("The response of ServiceProfilesApi->create_service_profile_action:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->create_service_profile_action: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **service_profile_action_request** | [**ServiceProfileActionRequest**](ServiceProfileActionRequest.md)|  | 

### Return type

[**ServiceProfileActionResponse**](ServiceProfileActionResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_service_profile_by_uuid**
> ServiceProfile delete_service_profile_by_uuid(service_profile_id)

Delete Service Profile

delete Service Profile by UUID

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.service_profile import ServiceProfile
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID

    try:
        # Delete Service Profile
        api_response = api_instance.delete_service_profile_by_uuid(service_profile_id)
        print("The response of ServiceProfilesApi->delete_service_profile_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->delete_service_profile_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 

### Return type

[**ServiceProfile**](ServiceProfile.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Delete operation |  * ETag -  <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_service_profile_by_uuid**
> ServiceProfile get_service_profile_by_uuid(service_profile_id, view_point=view_point)

Get Service Profile

Get service profile by UUID. View Point parameter if set to zSide will give seller's view of the profile otherwise buyer's view

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.list_service_profiles_view_point_parameter import ListServiceProfilesViewPointParameter
from equinix.services.fabricv4.models.service_profile import ServiceProfile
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    view_point = aSide # ListServiceProfilesViewPointParameter | flips view between buyer and seller representation (optional) (default to aSide)

    try:
        # Get Service Profile
        api_response = api_instance.get_service_profile_by_uuid(service_profile_id, view_point=view_point)
        print("The response of ServiceProfilesApi->get_service_profile_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->get_service_profile_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **view_point** | [**ListServiceProfilesViewPointParameter**](.md)| flips view between buyer and seller representation | [optional] [default to aSide]

### Return type

[**ServiceProfile**](ServiceProfile.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  * ETag -  <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_service_profile_environments_by_uuid**
> ProviderEnvironments get_service_profile_environments_by_uuid(service_profile_id, offset=offset, limit=limit)

Get Service Profile Environments

Get service profile provider environments by UUID <sup color='red'>Beta</sup></font>

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.provider_environments import ProviderEnvironments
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Service Profile Environments
        api_response = api_instance.get_service_profile_environments_by_uuid(service_profile_id, offset=offset, limit=limit)
        print("The response of ServiceProfilesApi->get_service_profile_environments_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->get_service_profile_environments_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**ProviderEnvironments**](ProviderEnvironments.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_service_profile_metros_by_uuid**
> ServiceMetros get_service_profile_metros_by_uuid(service_profile_id, offset=offset, limit=limit)

Get Service Profile Metros

Get service profile metros by UUID

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.service_metros import ServiceMetros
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Service Profile Metros
        api_response = api_instance.get_service_profile_metros_by_uuid(service_profile_id, offset=offset, limit=limit)
        print("The response of ServiceProfilesApi->get_service_profile_metros_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->get_service_profile_metros_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**ServiceMetros**](ServiceMetros.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_service_profiles**
> ServiceProfiles list_service_profiles(offset=offset, limit=limit, view_point=view_point)

List Service Profiles

The API request returns all Equinix Fabric Service Profiles in accordance with the view point requested

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.list_service_profiles_view_point_parameter import ListServiceProfilesViewPointParameter
from equinix.services.fabricv4.models.service_profiles import ServiceProfiles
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)
    view_point = aSide # ListServiceProfilesViewPointParameter | flips view between buyer and seller representation (optional) (default to aSide)

    try:
        # List Service Profiles
        api_response = api_instance.list_service_profiles(offset=offset, limit=limit, view_point=view_point)
        print("The response of ServiceProfilesApi->list_service_profiles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->list_service_profiles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 
 **view_point** | [**ListServiceProfilesViewPointParameter**](.md)| flips view between buyer and seller representation | [optional] [default to aSide]

### Return type

[**ServiceProfiles**](ServiceProfiles.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_service_profile_by_uuid**
> ServiceProfile put_service_profile_by_uuid(service_profile_id, if_match, service_profile_request)

Replace Service Profile

This API request replaces a service profile definition

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.service_profile import ServiceProfile
from equinix.services.fabricv4.models.service_profile_request import ServiceProfileRequest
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    if_match = 'if_match_example' # str | conditional request
    service_profile_request = {"name":"Service Profile 2","description":"Sample_description","type":"L2_PROFILE","notifications":[{"emails":["someone@sample.com"],"type":"BANDWIDTH_ALERT"}],"visibility":"PUBLIC","allowedEmails":["test@equinix.com","testagain@equinix.com"],"ports":[{"uuid":"c791f8cb-5cc9-cc90-8ce0-306a5c00a4ee","type":"XF_PORT","location":{"metroCode":"SY"}}],"marketingInfo":{"promotion":true},"accessPointTypeConfigs":[{"type":"COLO","connectionRedundancyRequired":false,"selectiveRedundancy":false,"allowBandwidthAutoApproval":false,"allowRemoteConnections":false,"connectionLabel":"true1","enableAutoGenerateServiceKey":false,"bandwidthAlertThreshold":10,"allowCustomBandwidth":true,"apiConfig":{"apiAvailable":false,"equinixManagedVlan":true,"bandwidthFromApi":false,"integrationId":null,"equinixManagedPort":true},"authenticationKey":{"required":false,"label":"Service Key","description":"XYZ"},"supportedBandwidths":[100,500]}]} # ServiceProfileRequest | 

    try:
        # Replace Service Profile
        api_response = api_instance.put_service_profile_by_uuid(service_profile_id, if_match, service_profile_request)
        print("The response of ServiceProfilesApi->put_service_profile_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->put_service_profile_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **if_match** | **str**| conditional request | 
 **service_profile_request** | [**ServiceProfileRequest**](ServiceProfileRequest.md)|  | 

### Return type

[**ServiceProfile**](ServiceProfile.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Successful Put operation |  * ETag -  <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_service_profiles**
> ServiceProfiles search_service_profiles(service_profile_search_request, view_point=view_point)

Search Service Profiles

Search service profiles by search criteria

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.list_service_profiles_view_point_parameter import ListServiceProfilesViewPointParameter
from equinix.services.fabricv4.models.service_profile_search_request import ServiceProfileSearchRequest
from equinix.services.fabricv4.models.service_profiles import ServiceProfiles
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_search_request = {"filter":{"property":"/uuid","operator":"=","values":["13100b2d-234f-4425-ab5c-1449d4b806be"]},"pagination":{"offset":0,"limit":20},"sort":[{"direction":"DESC","property":"/changeLog/updatedDateTime"}]} # ServiceProfileSearchRequest | 
    view_point = aSide # ListServiceProfilesViewPointParameter | flips view between buyer and seller representation (optional) (default to aSide)

    try:
        # Search Service Profiles
        api_response = api_instance.search_service_profiles(service_profile_search_request, view_point=view_point)
        print("The response of ServiceProfilesApi->search_service_profiles:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->search_service_profiles: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_search_request** | [**ServiceProfileSearchRequest**](ServiceProfileSearchRequest.md)|  | 
 **view_point** | [**ListServiceProfilesViewPointParameter**](.md)| flips view between buyer and seller representation | [optional] [default to aSide]

### Return type

[**ServiceProfiles**](ServiceProfiles.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **service_profile_environment_action**
> EnvironmentActionResponse service_profile_environment_action(service_profile_id, environment_id, environment_action_request)

Create Service Profile Environment Action

This API provides capability to perform actions on a service profile environment, such as validating an activation key.<sup color='red'>Beta</sup></font>

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.environment_action_request import EnvironmentActionRequest
from equinix.services.fabricv4.models.environment_action_response import EnvironmentActionResponse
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    environment_id = 'environment_id_example' # str | Provider Environment Reference
    environment_action_request = {"type":"VALIDATE_ACTIVATION_KEY","keyDetails":{"value":"key_here"}} # EnvironmentActionRequest | 

    try:
        # Create Service Profile Environment Action
        api_response = api_instance.service_profile_environment_action(service_profile_id, environment_id, environment_action_request)
        print("The response of ServiceProfilesApi->service_profile_environment_action:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->service_profile_environment_action: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **environment_id** | **str**| Provider Environment Reference | 
 **environment_action_request** | [**EnvironmentActionRequest**](EnvironmentActionRequest.md)|  | 

### Return type

[**EnvironmentActionResponse**](EnvironmentActionResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful service profile environment action operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_service_profile_by_uuid**
> ServiceProfile update_service_profile_by_uuid(service_profile_id, service_profile_update_operation)

Update Service Profile

Update Service Profile by UUID

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.service_profile import ServiceProfile
from equinix.services.fabricv4.models.service_profile_update_operation import ServiceProfileUpdateOperation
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
    api_instance = equinix.services.fabricv4.ServiceProfilesApi(api_client)
    service_profile_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Service Profile UUID
    service_profile_update_operation = [{"op":"add","path":"/tags","value":["sample_tag"]}] # List[ServiceProfileUpdateOperation] | 

    try:
        # Update Service Profile
        api_response = api_instance.update_service_profile_by_uuid(service_profile_id, service_profile_update_operation)
        print("The response of ServiceProfilesApi->update_service_profile_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ServiceProfilesApi->update_service_profile_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_profile_id** | **UUID**| Service Profile UUID | 
 **service_profile_update_operation** | [**List[ServiceProfileUpdateOperation]**](ServiceProfileUpdateOperation.md)|  | 

### Return type

[**ServiceProfile**](ServiceProfile.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json; charset=UTF-8, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Patch operation |  * ETag -  <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

