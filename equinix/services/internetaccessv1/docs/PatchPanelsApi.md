# equinix.services.internetaccessv1.PatchPanelsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_patch_panels**](PatchPanelsApi.md#get_patch_panels) | **GET** /internetAccess/v1/patchPanels | Get list of available Patch Panels


# **get_patch_panels**
> PatchPanelsPage get_patch_panels(location_ibx, account_account_number, cage_space_id, cabinet_space_id, media_types_name=media_types_name, offset=offset, limit=limit)

Get list of available Patch Panels

Only Cages available for EIA should be returned


### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.patch_panels_page import PatchPanelsPage
from equinix.services.internetaccessv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.internetaccessv1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.internetaccessv1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.internetaccessv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.internetaccessv1.PatchPanelsApi(api_client)
    location_ibx = 'CH2' # str | IBX code for given location
    account_account_number = '123111232' # str | Account number
    cage_space_id = 'CH2:03:00603' # str | Cage space ID
    cabinet_space_id = 'CH1:01:011201:0204' # str | Cabinet space ID
    media_types_name = 'SINGLE_MODE_FIBER' # str | Media Type (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Get list of available Patch Panels
        api_response = api_instance.get_patch_panels(location_ibx, account_account_number, cage_space_id, cabinet_space_id, media_types_name=media_types_name, offset=offset, limit=limit)
        print("The response of PatchPanelsApi->get_patch_panels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PatchPanelsApi->get_patch_panels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **location_ibx** | **str**| IBX code for given location | 
 **account_account_number** | **str**| Account number | 
 **cage_space_id** | **str**| Cage space ID | 
 **cabinet_space_id** | **str**| Cabinet space ID | 
 **media_types_name** | **str**| Media Type | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**PatchPanelsPage**](PatchPanelsPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of Patch Panels |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

