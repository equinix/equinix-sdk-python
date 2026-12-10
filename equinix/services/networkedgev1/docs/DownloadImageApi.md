# equinix.services.networkedgev1.DownloadImageApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_download_image_by_device_type**](DownloadImageApi.md#get_download_image_by_device_type) | **POST** /ne/v1/devices/{deviceType}/repositories/{version}/download | Download an Image
[**get_downloadable_images_by_device_type**](DownloadImageApi.md#get_downloadable_images_by_device_type) | **GET** /ne/v1/devices/{deviceType}/repositories | Get Downloadable Images


# **get_download_image_by_device_type**
> PostDownloadImageResponse get_download_image_by_device_type(device_type, version)

Download an Image

Returns a link to download image. You need to provide a device type and version as path parameters.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_type_code import DeviceTypeCode
from equinix.services.networkedgev1.models.post_download_image_response import PostDownloadImageResponse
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
    api_instance = equinix.services.networkedgev1.DownloadImageApi(api_client)
    device_type = equinix.services.networkedgev1.DeviceTypeCode() # DeviceTypeCode | Device type
    version = '17.06.01' # str | Version

    try:
        # Download an Image
        api_response = api_instance.get_download_image_by_device_type(device_type, version)
        print("The response of DownloadImageApi->get_download_image_by_device_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DownloadImageApi->get_download_image_by_device_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device_type** | [**DeviceTypeCode**](.md)| Device type | 
 **version** | **str**| Version | 

### Return type

[**PostDownloadImageResponse**](PostDownloadImageResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Download link of the image |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_downloadable_images_by_device_type**
> List[ListOfDownloadableImages] get_downloadable_images_by_device_type(device_type)

Get Downloadable Images

Returns the downloadable images of a device type. Pass any device type as a path parameter to get the list of downloadable images.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_type_code import DeviceTypeCode
from equinix.services.networkedgev1.models.list_of_downloadable_images import ListOfDownloadableImages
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
    api_instance = equinix.services.networkedgev1.DownloadImageApi(api_client)
    device_type = equinix.services.networkedgev1.DeviceTypeCode() # DeviceTypeCode | Device type

    try:
        # Get Downloadable Images
        api_response = api_instance.get_downloadable_images_by_device_type(device_type)
        print("The response of DownloadImageApi->get_downloadable_images_by_device_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DownloadImageApi->get_downloadable_images_by_device_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device_type** | [**DeviceTypeCode**](.md)| Device type | 

### Return type

[**List[ListOfDownloadableImages]**](ListOfDownloadableImages.md)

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

