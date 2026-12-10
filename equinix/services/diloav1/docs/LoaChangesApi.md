# equinix.services.diloav1.LoaChangesApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**find_change_by_uuid**](LoaChangesApi.md#find_change_by_uuid) | **GET** /diloa/v1/digitalLoas/{uuid}/changes/{changeUuid} | Get specified Digital LOA change
[**find_changes_by_loa_uuid**](LoaChangesApi.md#find_changes_by_loa_uuid) | **GET** /diloa/v1/digitalLoas/{uuid}/changes | Get specified Digital LOA changes


# **find_change_by_uuid**
> LoaChange find_change_by_uuid(uuid, change_uuid)

Get specified Digital LOA change

Returns details of a specified Digital LOA change.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.loa_change import LoaChange
from equinix.services.diloav1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.diloav1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.diloav1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.diloav1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.diloav1.LoaChangesApi(api_client)
    uuid = '079dc798-05e8-11ed-b939-0242ac120002' # str | Digital LOA unique identifier.
    change_uuid = '4c7d67e2-bbf2-4407-bcff-05a385ed0d4e' # str | Digital LOA change unique identifier.

    try:
        # Get specified Digital LOA change
        api_response = api_instance.find_change_by_uuid(uuid, change_uuid)
        print("The response of LoaChangesApi->find_change_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaChangesApi->find_change_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Digital LOA unique identifier. | 
 **change_uuid** | **str**| Digital LOA change unique identifier. | 

### Return type

[**LoaChange**](LoaChange.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Digital LOA change record |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **find_changes_by_loa_uuid**
> List[LoaChange] find_changes_by_loa_uuid(uuid)

Get specified Digital LOA changes

Returns a set of Digital LOA changes.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.loa_change import LoaChange
from equinix.services.diloav1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.diloav1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.diloav1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.diloav1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.diloav1.LoaChangesApi(api_client)
    uuid = '079dc798-05e8-11ed-b939-0242ac120002' # str | Digital LOA unique identifier.

    try:
        # Get specified Digital LOA changes
        api_response = api_instance.find_changes_by_loa_uuid(uuid)
        print("The response of LoaChangesApi->find_changes_by_loa_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaChangesApi->find_changes_by_loa_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Digital LOA unique identifier. | 

### Return type

[**List[LoaChange]**](LoaChange.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of Digital LOA changes |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

