# equinix.services.networkedgev1.DeviceBackupAndRestoreApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_restore_analysis_of_backup_by_uuid**](DeviceBackupAndRestoreApi.md#check_restore_analysis_of_backup_by_uuid) | **GET** /ne/v1/devices/{uuid}/restoreAnalysis | Checks Feasibility of Restore
[**create_device_backup**](DeviceBackupAndRestoreApi.md#create_device_backup) | **POST** /ne/v1/deviceBackups | Creates Device Backup
[**delete_device_backup_by_uuid**](DeviceBackupAndRestoreApi.md#delete_device_backup_by_uuid) | **DELETE** /ne/v1/deviceBackups/{uuid} | Delete Backup of Device
[**download_device_backup_by_uuid**](DeviceBackupAndRestoreApi.md#download_device_backup_by_uuid) | **GET** /ne/v1/deviceBackups/{uuid}/download | Download a Backup
[**get_details_of_backups_by_uuid**](DeviceBackupAndRestoreApi.md#get_details_of_backups_by_uuid) | **GET** /ne/v1/deviceBackups/{uuid} | Get Backups of Device By Uuid
[**get_device_backups**](DeviceBackupAndRestoreApi.md#get_device_backups) | **GET** /ne/v1/deviceBackups | Get Backups of Device
[**restore_device_backup_by_uuid**](DeviceBackupAndRestoreApi.md#restore_device_backup_by_uuid) | **PATCH** /ne/v1/devices/{uuid}/restore | Restores a backup
[**update_device_backup_by_uuid**](DeviceBackupAndRestoreApi.md#update_device_backup_by_uuid) | **PATCH** /ne/v1/deviceBackups/{uuid} | Update Device Backup


# **check_restore_analysis_of_backup_by_uuid**
> RestoreBackupInfoVerbose check_restore_analysis_of_backup_by_uuid(uuid, backup_uuid=backup_uuid)

Checks Feasibility of Restore

Checks the feasibility of restoring the backup of a virtual device. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.restore_backup_info_verbose import RestoreBackupInfoVerbose
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique ID of a device
    backup_uuid = '4cfb5675-5c3f-4275-adba-0c9e3c26c96b' # str | Unique ID of a backup (optional)

    try:
        # Checks Feasibility of Restore
        api_response = api_instance.check_restore_analysis_of_backup_by_uuid(uuid, backup_uuid=backup_uuid)
        print("The response of DeviceBackupAndRestoreApi->check_restore_analysis_of_backup_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->check_restore_analysis_of_backup_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of a device | 
 **backup_uuid** | **str**| Unique ID of a backup | [optional] 

### Return type

[**RestoreBackupInfoVerbose**](RestoreBackupInfoVerbose.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_device_backup**
> SshUserCreateResponse create_device_backup(request)

Creates Device Backup

Creates the backup of a virtual device. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_backup_create_request import DeviceBackupCreateRequest
from equinix.services.networkedgev1.models.ssh_user_create_response import SshUserCreateResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    request = equinix.services.networkedgev1.DeviceBackupCreateRequest() # DeviceBackupCreateRequest | Device backup info

    try:
        # Creates Device Backup
        api_response = api_instance.create_device_backup(request)
        print("The response of DeviceBackupAndRestoreApi->create_device_backup:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->create_device_backup: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **request** | [**DeviceBackupCreateRequest**](DeviceBackupCreateRequest.md)| Device backup info | 

### Return type

[**SshUserCreateResponse**](SshUserCreateResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  -  |
**400** | Bad Request |  -  |
**403** | Unauthorized User |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_device_backup_by_uuid**
> delete_device_backup_by_uuid(uuid)

Delete Backup of Device

Deletes a backup by its unique ID. Authorization checks are performed on users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    uuid = '4cfb5675-5c3f-4275-adba-0c9e3c26c96b' # str | Unique Id a backup

    try:
        # Delete Backup of Device
        api_instance.delete_device_backup_by_uuid(uuid)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->delete_device_backup_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id a backup | 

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
**204** | Deleted successfully. |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **download_device_backup_by_uuid**
> str download_device_backup_by_uuid(uuid)

Download a Backup

Downloads the backup of a device by its backup ID. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    uuid = '4cfb5675-5c3f-4275-adba-0c9e3c26c96b' # str | Unique ID of a backup

    try:
        # Download a Backup
        api_response = api_instance.download_device_backup_by_uuid(uuid)
        print("The response of DeviceBackupAndRestoreApi->download_device_backup_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->download_device_backup_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of a backup | 

### Return type

**str**

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_details_of_backups_by_uuid**
> DeviceBackupInfoVerbose get_details_of_backups_by_uuid(uuid)

Get Backups of Device By Uuid

Returns the details of a backup by its unique ID. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_backup_info_verbose import DeviceBackupInfoVerbose
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique ID of a backup

    try:
        # Get Backups of Device By Uuid
        api_response = api_instance.get_details_of_backups_by_uuid(uuid)
        print("The response of DeviceBackupAndRestoreApi->get_details_of_backups_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->get_details_of_backups_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of a backup | 

### Return type

[**DeviceBackupInfoVerbose**](DeviceBackupInfoVerbose.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_device_backups**
> GetDeviceBackupsResponse get_device_backups(project_ids=project_ids, virtual_device_uuid=virtual_device_uuid, status=status, offset=offset, limit=limit)

Get Backups of Device

Returns the backups of a virtual device. Authorization checks are performed on the users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_device_backups_response import GetDeviceBackupsResponse
from equinix.services.networkedgev1.models.get_device_backups_status_parameter import GetDeviceBackupsStatusParameter
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    project_ids = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectIds are different from default projectIds, must pass a projectIds parameter (optional)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique ID of a virtual device (optional)
    status = equinix.services.networkedgev1.GetDeviceBackupsStatusParameter() # GetDeviceBackupsStatusParameter | An array of status values (optional)
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)

    try:
        # Get Backups of Device
        api_response = api_instance.get_device_backups(project_ids=project_ids, virtual_device_uuid=virtual_device_uuid, status=status, offset=offset, limit=limit)
        print("The response of DeviceBackupAndRestoreApi->get_device_backups:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->get_device_backups: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **project_ids** | **str**| If projectIds are different from default projectIds, must pass a projectIds parameter | [optional] 
 **virtual_device_uuid** | **str**| Unique ID of a virtual device | [optional] 
 **status** | [**GetDeviceBackupsStatusParameter**](.md)| An array of status values | [optional] 
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]

### Return type

[**GetDeviceBackupsResponse**](GetDeviceBackupsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restore_device_backup_by_uuid**
> restore_device_backup_by_uuid(uuid, request)

Restores a backup

Restores any backup of a device. Authorization checks are performed on users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_backup_update_request import DeviceBackupUpdateRequest
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    uuid = '4cfb5675-5c3f-4275-adba-0c9e3c26c96b' # str | Unique ID of a backup
    request = equinix.services.networkedgev1.DeviceBackupUpdateRequest() # DeviceBackupUpdateRequest | Update device backup

    try:
        # Restores a backup
        api_instance.restore_device_backup_by_uuid(uuid, request)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->restore_device_backup_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of a backup | 
 **request** | [**DeviceBackupUpdateRequest**](DeviceBackupUpdateRequest.md)| Update device backup | 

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
**204** | The backup was successfully restored |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_device_backup_by_uuid**
> update_device_backup_by_uuid(uuid, request)

Update Device Backup

Updates the name of a backup. Authorization checks are performed on users of this API.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_backup_update_request import DeviceBackupUpdateRequest
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.DeviceBackupAndRestoreApi(api_client)
    uuid = '4cfb5675-5c3f-4275-adba-0c9e3c26c96b' # str | Unique ID of a backup
    request = equinix.services.networkedgev1.DeviceBackupUpdateRequest() # DeviceBackupUpdateRequest | Update device backup

    try:
        # Update Device Backup
        api_instance.update_device_backup_by_uuid(uuid, request)
    except Exception as e:
        print("Exception when calling DeviceBackupAndRestoreApi->update_device_backup_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique ID of a backup | 
 **request** | [**DeviceBackupUpdateRequest**](DeviceBackupUpdateRequest.md)| Update device backup | 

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
**204** | Updated successfully |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

