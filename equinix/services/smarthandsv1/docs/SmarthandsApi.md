# equinix.services.smarthandsv1.SmarthandsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_location**](SmarthandsApi.md#get_location) | **GET** /v1/orders/smarthands/locations | Get locations(ibx, cage) details for placing smart hands based on smart hands permission for user
[**handle_smart_hand_cable_request_order**](SmarthandsApi.md#handle_smart_hand_cable_request_order) | **POST** /v1/orders/smarthands/cableRequest | This API is used to request cables per your specifications for your equipment.
[**handle_smart_hand_cage_cleanup_order**](SmarthandsApi.md#handle_smart_hand_cage_cleanup_order) | **POST** /v1/orders/smarthands/cageCleanup | Request trash removal or cage cleanup
[**handle_smart_hand_cage_escort_order**](SmarthandsApi.md#handle_smart_hand_cage_escort_order) | **POST** /v1/orders/smarthands/cageEscort | Request a patch cable to be moved between devices
[**handle_smart_hand_locate_package_order**](SmarthandsApi.md#handle_smart_hand_locate_package_order) | **POST** /v1/orders/smarthands/locatePackage | Get the location of your package(s) at an IBX.
[**handle_smart_hand_move_jumper_cable_order**](SmarthandsApi.md#handle_smart_hand_move_jumper_cable_order) | **POST** /v1/orders/smarthands/moveJumperCable | This API is used to request a patch cable to be moved between devices.
[**handle_smart_hand_order**](SmarthandsApi.md#handle_smart_hand_order) | **POST** /v1/orders/smarthands/equipmentInstall | Request equipment installation per your specifications by an IBX Technician
[**handle_smart_hand_others_order**](SmarthandsApi.md#handle_smart_hand_others_order) | **POST** /v1/orders/smarthands/other | Request a Smart Hands order not listed in catalogue
[**handle_smart_hand_patch_cable_install_order**](SmarthandsApi.md#handle_smart_hand_patch_cable_install_order) | **POST** /v1/orders/smarthands/patchCableInstall | Request installation of a cross connect patch cable by an IBX Technician.
[**handle_smart_hand_patch_cable_removal_order**](SmarthandsApi.md#handle_smart_hand_patch_cable_removal_order) | **POST** /v1/orders/smarthands/patchCableRemoval | Request removal of a cross connect cable by an IBX Technician.
[**handle_smart_hand_pictures_document_order**](SmarthandsApi.md#handle_smart_hand_pictures_document_order) | **POST** /v1/orders/smarthands/picturesDocument | Request an IBX Technician to provide cage-related pictures or documentation.
[**handle_smart_hand_run_jumper_cable_order**](SmarthandsApi.md#handle_smart_hand_run_jumper_cable_order) | **POST** /v1/orders/smarthands/runJumperCable | This API is used to request a jumper cable to be ran between devices.
[**handle_smart_hand_shipment_unpack_order**](SmarthandsApi.md#handle_smart_hand_shipment_unpack_order) | **POST** /v1/orders/smarthands/shipmentUnpack | Request inbound shipment unpacking and packaging disposal.
[**smart_hand_types**](SmarthandsApi.md#smart_hand_types) | **GET** /v1/orders/smarthands/types | All supported smart hands types API.


# **get_location**
> GetLocation200Response get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)

Get locations(ibx, cage) details for placing smart hands based on smart hands permission for user

Get locations(ibx, cage) details for placing smart hands based on smart hands permission for user

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.get_location200_response import GetLocation200Response
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    detail = False # bool | When enable this flag returns detailed permission with Cage & Cabinets. (optional) (default to False)
    ibxs = 'ibxs_example' # str | Example: AM1,AM2 (optional)
    cages = 'cages_example' # str | Example: AM1:02:002MC1 (optional)

    try:
        # Get locations(ibx, cage) details for placing smart hands based on smart hands permission for user
        api_response = api_instance.get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)
        print("The response of SmarthandsApi->get_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmarthandsApi->get_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **detail** | **bool**| When enable this flag returns detailed permission with Cage &amp; Cabinets. | [optional] [default to False]
 **ibxs** | **str**| Example: AM1,AM2 | [optional] 
 **cages** | **str**| Example: AM1:02:002MC1 | [optional] 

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

# **handle_smart_hand_cable_request_order**
> handle_smart_hand_cable_request_order(authorization, body=body)

This API is used to request cables per your specifications for your equipment.

This API is used to request cables per your specifications for your equipment.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.cable_request_request import CableRequestRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.CableRequestRequest() # CableRequestRequest |  (optional)

    try:
        # This API is used to request cables per your specifications for your equipment.
        api_instance.handle_smart_hand_cable_request_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_cable_request_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**CableRequestRequest**](CableRequestRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_cage_cleanup_order**
> handle_smart_hand_cage_cleanup_order(authorization, body=body)

Request trash removal or cage cleanup

This API is used to request trash removal or cage cleanup

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.cage_cleanup_request import CageCleanupRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.CageCleanupRequest() # CageCleanupRequest |  (optional)

    try:
        # Request trash removal or cage cleanup
        api_instance.handle_smart_hand_cage_cleanup_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_cage_cleanup_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**CageCleanupRequest**](CageCleanupRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_cage_escort_order**
> handle_smart_hand_cage_escort_order(authorization, body=body)

Request a patch cable to be moved between devices

This API is used to request a patch cable to be moved between devices

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.cage_escort_request import CageEscortRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.CageEscortRequest() # CageEscortRequest |  (optional)

    try:
        # Request a patch cable to be moved between devices
        api_instance.handle_smart_hand_cage_escort_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_cage_escort_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**CageEscortRequest**](CageEscortRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_locate_package_order**
> handle_smart_hand_locate_package_order(authorization, body=body)

Get the location of your package(s) at an IBX.

This API is used to get the location of your package(s) at an IBX.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.locate_package_request import LocatePackageRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.LocatePackageRequest() # LocatePackageRequest |  (optional)

    try:
        # Get the location of your package(s) at an IBX.
        api_instance.handle_smart_hand_locate_package_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_locate_package_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**LocatePackageRequest**](LocatePackageRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_move_jumper_cable_order**
> handle_smart_hand_move_jumper_cable_order(authorization, body=body)

This API is used to request a patch cable to be moved between devices.

This API is used to request a patch cable to be moved between devices.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.move_jumper_cable_request import MoveJumperCableRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.MoveJumperCableRequest() # MoveJumperCableRequest |  (optional)

    try:
        # This API is used to request a patch cable to be moved between devices.
        api_instance.handle_smart_hand_move_jumper_cable_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_move_jumper_cable_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**MoveJumperCableRequest**](MoveJumperCableRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_order**
> handle_smart_hand_order(authorization, body=body)

Request equipment installation per your specifications by an IBX Technician

Request equipment installation per your specifications by an IBX Technician

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.equipment_install_request import EquipmentInstallRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.EquipmentInstallRequest() # EquipmentInstallRequest |  (optional)

    try:
        # Request equipment installation per your specifications by an IBX Technician
        api_instance.handle_smart_hand_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**EquipmentInstallRequest**](EquipmentInstallRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_others_order**
> handle_smart_hand_others_order(authorization, body=body)

Request a Smart Hands order not listed in catalogue

This API is used to request a Smart Hands order not listed in catalogue

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.other_request import OtherRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.OtherRequest() # OtherRequest |  (optional)

    try:
        # Request a Smart Hands order not listed in catalogue
        api_instance.handle_smart_hand_others_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_others_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**OtherRequest**](OtherRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_patch_cable_install_order**
> handle_smart_hand_patch_cable_install_order(authorization, body=body)

Request installation of a cross connect patch cable by an IBX Technician.

Request installation of a cross connect patch cable by an IBX Technician.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.patch_cable_install_request import PatchCableInstallRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.PatchCableInstallRequest() # PatchCableInstallRequest |  (optional)

    try:
        # Request installation of a cross connect patch cable by an IBX Technician.
        api_instance.handle_smart_hand_patch_cable_install_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_patch_cable_install_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**PatchCableInstallRequest**](PatchCableInstallRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_patch_cable_removal_order**
> handle_smart_hand_patch_cable_removal_order(authorization, body=body)

Request removal of a cross connect cable by an IBX Technician.

Request removal of a cross connect cable by an IBX Technician.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.patch_cable_removal_request import PatchCableRemovalRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.PatchCableRemovalRequest() # PatchCableRemovalRequest |  (optional)

    try:
        # Request removal of a cross connect cable by an IBX Technician.
        api_instance.handle_smart_hand_patch_cable_removal_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_patch_cable_removal_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**PatchCableRemovalRequest**](PatchCableRemovalRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_pictures_document_order**
> handle_smart_hand_pictures_document_order(authorization, body=body)

Request an IBX Technician to provide cage-related pictures or documentation.

Request an IBX Technician to provide cage-related pictures or documentation.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.pictures_document_request import PicturesDocumentRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.PicturesDocumentRequest() # PicturesDocumentRequest |  (optional)

    try:
        # Request an IBX Technician to provide cage-related pictures or documentation.
        api_instance.handle_smart_hand_pictures_document_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_pictures_document_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**PicturesDocumentRequest**](PicturesDocumentRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_run_jumper_cable_order**
> handle_smart_hand_run_jumper_cable_order(authorization, body=body)

This API is used to request a jumper cable to be ran between devices.

This API is used to request a jumper cable to be ran between devices.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.run_jumper_cable_request import RunJumperCableRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.RunJumperCableRequest() # RunJumperCableRequest |  (optional)

    try:
        # This API is used to request a jumper cable to be ran between devices.
        api_instance.handle_smart_hand_run_jumper_cable_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_run_jumper_cable_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**RunJumperCableRequest**](RunJumperCableRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **handle_smart_hand_shipment_unpack_order**
> handle_smart_hand_shipment_unpack_order(authorization, body=body)

Request inbound shipment unpacking and packaging disposal.

This API is used to request inbound shipment unpacking and packaging disposal.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.shipment_unpack_request import ShipmentUnpackRequest
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.smarthandsv1.ShipmentUnpackRequest() # ShipmentUnpackRequest |  (optional)

    try:
        # Request inbound shipment unpacking and packaging disposal.
        api_instance.handle_smart_hand_shipment_unpack_order(authorization, body=body)
    except Exception as e:
        print("Exception when calling SmarthandsApi->handle_smart_hand_shipment_unpack_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**ShipmentUnpackRequest**](ShipmentUnpackRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **smart_hand_types**
> SmartHandTypes200Response smart_hand_types(authorization)

All supported smart hands types API.

Smart Hands Types API provides all types of supported smart hands.

### Example


```python
import equinix.services.smarthandsv1
from equinix.services.smarthandsv1.models.smart_hand_types200_response import SmartHandTypes200Response
from equinix.services.smarthandsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.smarthandsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.smarthandsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.smarthandsv1.SmarthandsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.

    try:
        # All supported smart hands types API.
        api_response = api_instance.smart_hand_types(authorization)
        print("The response of SmarthandsApi->smart_hand_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmarthandsApi->smart_hand_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 

### Return type

[**SmartHandTypes200Response**](SmartHandTypes200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

