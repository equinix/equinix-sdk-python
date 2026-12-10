# equinix.services.diloav1.LoaApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_by_uuid**](LoaApi.md#cancel_by_uuid) | **DELETE** /diloa/v1/digitalLoas/{uuid} | Delete Digital LOA document
[**create**](LoaApi.md#create) | **POST** /diloa/v1/digitalLoas | Create Digital LOA document
[**find_by_uuid**](LoaApi.md#find_by_uuid) | **GET** /diloa/v1/digitalLoas/{uuid} | Get specified Digital LOA document.
[**patch_by_uuid**](LoaApi.md#patch_by_uuid) | **PATCH** /diloa/v1/digitalLoas/{uuid} | Modify a Digital LOA document
[**perform_action**](LoaApi.md#perform_action) | **POST** /diloa/v1/digitalLoas/{uuid}/actions | Perform action on Digital LOA document.
[**search**](LoaApi.md#search) | **POST** /diloa/v1/digitalLoas/search | Retrieve Digital LOA Documents


# **cancel_by_uuid**
> cancel_by_uuid(uuid)

Delete Digital LOA document

Invalidates a specified Digital LOA document and sets its status to CANCELLED.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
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
    api_instance = equinix.services.diloav1.LoaApi(api_client)
    uuid = '079dc798-05e8-11ed-b939-0242ac120002' # str | Digital LOA document identifier.

    try:
        # Delete Digital LOA document
        api_instance.cancel_by_uuid(uuid)
    except Exception as e:
        print("Exception when calling LoaApi->cancel_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Digital LOA document identifier. | 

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
**204** | LOA successfully cancelled |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create**
> LoaBasic create(create_loa)

Create Digital LOA document

Creates a Digital LOA document.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.create_loa import CreateLoa
from equinix.services.diloav1.models.loa_basic import LoaBasic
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
    api_instance = equinix.services.diloav1.LoaApi(api_client)
    create_loa = equinix.services.diloav1.CreateLoa() # CreateLoa | 

    try:
        # Create Digital LOA document
        api_response = api_instance.create(create_loa)
        print("The response of LoaApi->create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaApi->create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_loa** | [**CreateLoa**](CreateLoa.md)|  | 

### Return type

[**LoaBasic**](LoaBasic.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Created Digital Loa UUID |  * Location - response header - location of a resource <br>  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **find_by_uuid**
> Loa find_by_uuid(uuid)

Get specified Digital LOA document.

Returns details of a specified Digital LOA document.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.loa import Loa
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
    api_instance = equinix.services.diloav1.LoaApi(api_client)
    uuid = '079dc798-05e8-11ed-b939-0242ac120002' # str | Digital LOA document identifier.

    try:
        # Get specified Digital LOA document.
        api_response = api_instance.find_by_uuid(uuid)
        print("The response of LoaApi->find_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaApi->find_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Digital LOA document identifier. | 

### Return type

[**Loa**](Loa.md)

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
**404** | Not Found |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_by_uuid**
> Loa patch_by_uuid(uuid, patch_document)

Modify a Digital LOA document

Modifies a given Digital LOA document.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.loa import Loa
from equinix.services.diloav1.models.patch_document import PatchDocument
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
    api_instance = equinix.services.diloav1.LoaApi(api_client)
    uuid = '079dc798-05e8-11ed-b939-0242ac120002' # str | Digital LOA document identifier.
    patch_document = [equinix.services.diloav1.PatchDocument()] # List[PatchDocument] | 

    try:
        # Modify a Digital LOA document
        api_response = api_instance.patch_by_uuid(uuid, patch_document)
        print("The response of LoaApi->patch_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaApi->patch_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Digital LOA document identifier. | 
 **patch_document** | [**List[PatchDocument]**](PatchDocument.md)|  | 

### Return type

[**Loa**](Loa.md)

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
**404** | Not Found |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **perform_action**
> Loa perform_action(uuid, user_action)

Perform action on Digital LOA document.

Performs an action on a given Digital LOA document.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.loa import Loa
from equinix.services.diloav1.models.user_action import UserAction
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
    api_instance = equinix.services.diloav1.LoaApi(api_client)
    uuid = '079dc798-05e8-11ed-b939-0242ac120002' # str | Digital LOA document identifier.
    user_action = equinix.services.diloav1.UserAction() # UserAction | 

    try:
        # Perform action on Digital LOA document.
        api_response = api_instance.perform_action(uuid, user_action)
        print("The response of LoaApi->perform_action:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaApi->perform_action: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Digital LOA document identifier. | 
 **user_action** | [**UserAction**](UserAction.md)|  | 

### Return type

[**Loa**](Loa.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Action performed |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not found |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search**
> PageableAndSortableLoa search(loa_search, offset=offset, limit=limit, sort=sort)

Retrieve Digital LOA Documents

Returns Digital LOA documents that match the specified criteria.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.diloav1
from equinix.services.diloav1.models.loa_search import LoaSearch
from equinix.services.diloav1.models.pageable_and_sortable_loa import PageableAndSortableLoa
from equinix.services.diloav1.models.search_sort_parameter_inner import SearchSortParameterInner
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
    api_instance = equinix.services.diloav1.LoaApi(api_client)
    loa_search = equinix.services.diloav1.LoaSearch() # LoaSearch | 
    offset = 0 # int | Index of the first item returned in the response. (optional) (default to 0)
    limit = 20 # int | Maximum number of items returned per page. (optional) (default to 20)
    sort = [equinix.services.diloav1.SearchSortParameterInner()] # List[SearchSortParameterInner] | Search results sorting settings:   * `/` - Ascending, i.e. '/expiryDateTime'   * `-/` - Descending, i.e. '-/expiryDateTime'  (optional)

    try:
        # Retrieve Digital LOA Documents
        api_response = api_instance.search(loa_search, offset=offset, limit=limit, sort=sort)
        print("The response of LoaApi->search:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LoaApi->search: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **loa_search** | [**LoaSearch**](LoaSearch.md)|  | 
 **offset** | **int**| Index of the first item returned in the response. | [optional] [default to 0]
 **limit** | **int**| Maximum number of items returned per page. | [optional] [default to 20]
 **sort** | [**List[SearchSortParameterInner]**](SearchSortParameterInner.md)| Search results sorting settings:   * &#x60;/&#x60; - Ascending, i.e. &#39;/expiryDateTime&#39;   * &#x60;-/&#x60; - Descending, i.e. &#39;-/expiryDateTime&#39;  | [optional] 

### Return type

[**PageableAndSortableLoa**](PageableAndSortableLoa.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of Digital LOA documents related with user organization |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Something went wrong please contact customer service. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

