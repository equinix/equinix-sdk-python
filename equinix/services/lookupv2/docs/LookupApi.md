# equinix.services.lookupv2.LookupApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_locations_by_permission_code**](LookupApi.md#get_locations_by_permission_code) | **GET** /colocations/v2/locations | Get Locations by permission code
[**retrieve_all_patch_panels**](LookupApi.md#retrieve_all_patch_panels) | **GET** /colocations/v2/patchPanels | Retrieve all patch panels
[**retrieve_list_of_connection_services**](LookupApi.md#retrieve_list_of_connection_services) | **GET** /colocations/v2/connectionServices | Retrieve list of connection services
[**retrieve_list_of_providers**](LookupApi.md#retrieve_list_of_providers) | **GET** /colocations/v2/providers | Retrieve list of providers
[**retrieve_patch_panel_details**](LookupApi.md#retrieve_patch_panel_details) | **GET** /colocations/v2/patchPanels/{patchPanelId} | Retrieve patch panel details


# **get_locations_by_permission_code**
> LocationsDetailsResponse get_locations_by_permission_code(permission_code, ibxs=ibxs, provider_account_number=provider_account_number, a_side_ibx=a_side_ibx, connection_service=connection_service, details=details)

Get Locations by permission code

This method retrieves all the user’s IBX locations, accounts, cages and cabinets information according to their ordering permission. This includes A-side and Z-side location information for a cross connect order.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.lookupv2
from equinix.services.lookupv2.models.get_locations_by_permission_code_permission_code_parameter import GetLocationsByPermissionCodePermissionCodeParameter
from equinix.services.lookupv2.models.locations_details_response import LocationsDetailsResponse
from equinix.services.lookupv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.lookupv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.lookupv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.lookupv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.lookupv2.LookupApi(api_client)
    permission_code = equinix.services.lookupv2.GetLocationsByPermissionCodePermissionCodeParameter() # GetLocationsByPermissionCodePermissionCodeParameter | List of Permission code to be filtered
    ibxs = ['ibxs_example'] # List[str] | List of IBXs to be filtered (optional)
    provider_account_number = 'provider_account_number_example' # str | The service provider's account number (Z-side) linked to their cage. Mandatory when used together with `aSideIbx`. This is only applicable when permissionCode is `CROSS_CONNECT` (optional)
    a_side_ibx = 'a_side_ibx_example' # str | A-Side IBX details to fetch the (Z-side). This is only applicable when permissionCode is `CROSS_CONNECT` (optional)
    connection_service = 'connection_service_example' # str | Type of connection service to fetch the Z-side details. This is only applicable when permissionCode is `CROSS_CONNECT` and is required when searching for zSide details. (optional)
    details = False # bool | When `true`, API response returns cage, cabinet and account details (optional) (default to False)

    try:
        # Get Locations by permission code
        api_response = api_instance.get_locations_by_permission_code(permission_code, ibxs=ibxs, provider_account_number=provider_account_number, a_side_ibx=a_side_ibx, connection_service=connection_service, details=details)
        print("The response of LookupApi->get_locations_by_permission_code:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->get_locations_by_permission_code: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **permission_code** | [**GetLocationsByPermissionCodePermissionCodeParameter**](.md)| List of Permission code to be filtered | 
 **ibxs** | [**List[str]**](str.md)| List of IBXs to be filtered | [optional] 
 **provider_account_number** | **str**| The service provider&#39;s account number (Z-side) linked to their cage. Mandatory when used together with &#x60;aSideIbx&#x60;. This is only applicable when permissionCode is &#x60;CROSS_CONNECT&#x60; | [optional] 
 **a_side_ibx** | **str**| A-Side IBX details to fetch the (Z-side). This is only applicable when permissionCode is &#x60;CROSS_CONNECT&#x60; | [optional] 
 **connection_service** | **str**| Type of connection service to fetch the Z-side details. This is only applicable when permissionCode is &#x60;CROSS_CONNECT&#x60; and is required when searching for zSide details. | [optional] 
 **details** | **bool**| When &#x60;true&#x60;, API response returns cage, cabinet and account details | [optional] [default to False]

### Return type

[**LocationsDetailsResponse**](LocationsDetailsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_all_patch_panels**
> List[PatchPanelResponse] retrieve_all_patch_panels(cabinet_id, provider_account_number=provider_account_number, a_side_ibx=a_side_ibx, account_number=account_number)

Retrieve all patch panels

This method retrieves all available patch panels associated with a cabinet for a user with cross connects ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.lookupv2
from equinix.services.lookupv2.models.patch_panel_response import PatchPanelResponse
from equinix.services.lookupv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.lookupv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.lookupv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.lookupv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.lookupv2.LookupApi(api_client)
    cabinet_id = 'cabinet_id_example' # str | ID of the cabinet
    provider_account_number = 'provider_account_number_example' # str | The service provider's account number (Z-side) linked to their cage. Mandatory when used together with `aSideIbx` (optional)
    a_side_ibx = 'a_side_ibx_example' # str | The IBX location code for A-Side. When used together with `providerAccountNumber`, this returns Z-side patch panel details. (optional)
    account_number = 'account_number_example' # str | Account number is only required when cabinet is shared. (optional)

    try:
        # Retrieve all patch panels
        api_response = api_instance.retrieve_all_patch_panels(cabinet_id, provider_account_number=provider_account_number, a_side_ibx=a_side_ibx, account_number=account_number)
        print("The response of LookupApi->retrieve_all_patch_panels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->retrieve_all_patch_panels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cabinet_id** | **str**| ID of the cabinet | 
 **provider_account_number** | **str**| The service provider&#39;s account number (Z-side) linked to their cage. Mandatory when used together with &#x60;aSideIbx&#x60; | [optional] 
 **a_side_ibx** | **str**| The IBX location code for A-Side. When used together with &#x60;providerAccountNumber&#x60;, this returns Z-side patch panel details. | [optional] 
 **account_number** | **str**| Account number is only required when cabinet is shared. | [optional] 

### Return type

[**List[PatchPanelResponse]**](PatchPanelResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_list_of_connection_services**
> List[ConnectionServicesDetailsInner] retrieve_list_of_connection_services(ibx)

Retrieve list of connection services

This method retrieves a list of supported connection services such as media types, protocol types, connector types and circuit counts.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.lookupv2
from equinix.services.lookupv2.models.connection_services_details_inner import ConnectionServicesDetailsInner
from equinix.services.lookupv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.lookupv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.lookupv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.lookupv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.lookupv2.LookupApi(api_client)
    ibx = 'ibx_example' # str | IBX

    try:
        # Retrieve list of connection services
        api_response = api_instance.retrieve_list_of_connection_services(ibx)
        print("The response of LookupApi->retrieve_list_of_connection_services:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->retrieve_list_of_connection_services: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ibx** | **str**| IBX | 

### Return type

[**List[ConnectionServicesDetailsInner]**](ConnectionServicesDetailsInner.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_list_of_providers**
> List[Provider] retrieve_list_of_providers(cage_id, account_number)

Retrieve list of providers

This method retrieves all available cross connect service providers to a user with cross connects ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.lookupv2
from equinix.services.lookupv2.models.provider import Provider
from equinix.services.lookupv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.lookupv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.lookupv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.lookupv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.lookupv2.LookupApi(api_client)
    cage_id = 'cage_id_example' # str | Cage ID
    account_number = 'account_number_example' # str | Account number of A-Side cage

    try:
        # Retrieve list of providers
        api_response = api_instance.retrieve_list_of_providers(cage_id, account_number)
        print("The response of LookupApi->retrieve_list_of_providers:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->retrieve_list_of_providers: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cage_id** | **str**| Cage ID | 
 **account_number** | **str**| Account number of A-Side cage | 

### Return type

[**List[Provider]**](Provider.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_patch_panel_details**
> PatchPanelDetails retrieve_patch_panel_details(patch_panel_id, provider_account_number=provider_account_number, a_side_ibx=a_side_ibx, account_number=account_number)

Retrieve patch panel details

This method retrieves details of a patch panel by its ID to a user with cross connects ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.lookupv2
from equinix.services.lookupv2.models.patch_panel_details import PatchPanelDetails
from equinix.services.lookupv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.lookupv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.lookupv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.lookupv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.lookupv2.LookupApi(api_client)
    patch_panel_id = 'patch_panel_id_example' # str | ID of patch panel
    provider_account_number = 'provider_account_number_example' # str | The service provider's account number (Z-side) linked to their cage. Mandatory when used together with `aSideIbx` (optional)
    a_side_ibx = 'a_side_ibx_example' # str | The IBX location code for A-Side. When used together with `providerAccountNumber` and `accountNumber`, this returns Z-side patch panel details. (optional)
    account_number = 'account_number_example' # str | A-Side cage account number (optional)

    try:
        # Retrieve patch panel details
        api_response = api_instance.retrieve_patch_panel_details(patch_panel_id, provider_account_number=provider_account_number, a_side_ibx=a_side_ibx, account_number=account_number)
        print("The response of LookupApi->retrieve_patch_panel_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->retrieve_patch_panel_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **patch_panel_id** | **str**| ID of patch panel | 
 **provider_account_number** | **str**| The service provider&#39;s account number (Z-side) linked to their cage. Mandatory when used together with &#x60;aSideIbx&#x60; | [optional] 
 **a_side_ibx** | **str**| The IBX location code for A-Side. When used together with &#x60;providerAccountNumber&#x60; and &#x60;accountNumber&#x60;, this returns Z-side patch panel details. | [optional] 
 **account_number** | **str**| A-Side cage account number | [optional] 

### Return type

[**PatchPanelDetails**](PatchPanelDetails.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

