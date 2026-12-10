# equinix.services.smartviewv2.SmartViewAssetsAPIsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_affected_asset**](SmartViewAssetsAPIsApi.md#get_affected_asset) | **GET** /smartview/v1/asset/tagpoint/affected-assets | Retrieve affected customers assets hierarchy
[**get_asset**](SmartViewAssetsAPIsApi.md#get_asset) | **GET** /smartview/v1/asset/list | Retrieve assets list information
[**get_asset_details**](SmartViewAssetsAPIsApi.md#get_asset_details) | **GET** /smartview/v1/asset/details | Retrieve details for an asset
[**get_current_tag_point**](SmartViewAssetsAPIsApi.md#get_current_tag_point) | **GET** /smartview/v1/asset/tagpoint/current | Retrieve latest tag point data
[**post_asset_details**](SmartViewAssetsAPIsApi.md#post_asset_details) | **POST** /smartview/v1/asset/details | Retrieve asset details
[**post_current_tag_point**](SmartViewAssetsAPIsApi.md#post_current_tag_point) | **POST** /smartview/v1/asset/tagpoint/current | Retrieve current tag points data
[**search_asset**](SmartViewAssetsAPIsApi.md#search_asset) | **GET** /smartview/v1/asset/search | Search for Assets matching the identifiers


# **get_affected_asset**
> HierarchyNodeForAssetAPI get_affected_asset(account_no, ibx, asset_id, classification)

Retrieve affected customers assets hierarchy

This endpoint returns information regarding the affected assets of customers for a given asset identifier


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_asset_classification_parameter import GetAssetClassificationParameter
from equinix.services.smartviewv2.models.hierarchy_node_for_asset_api import HierarchyNodeForAssetAPI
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    account_no = 'account_no_example' # str | customer account number
    ibx = 'ibx_example' # str | ibx code
    asset_id = 'asset_id_example' # str | asset id
    classification = equinix.services.smartviewv2.GetAssetClassificationParameter() # GetAssetClassificationParameter | asset classification(Electrical, Mechanical)

    try:
        # Retrieve affected customers assets hierarchy
        api_response = api_instance.get_affected_asset(account_no, ibx, asset_id, classification)
        print("The response of SmartViewAssetsAPIsApi->get_affected_asset:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->get_affected_asset: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| customer account number | 
 **ibx** | **str**| ibx code | 
 **asset_id** | **str**| asset id | 
 **classification** | [**GetAssetClassificationParameter**](.md)| asset classification(Electrical, Mechanical) | 

### Return type

[**HierarchyNodeForAssetAPI**](HierarchyNodeForAssetAPI.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Affect Customer Circuits ( Cage &gt; Cabinet &gt; Circuit hierarchy ) |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_asset**
> AssetsList get_asset(account_no, ibx, classification, cages=cages)

Retrieve assets list information

This endpoint returns information about asset in a hierarchical structure (category / template / asset) based on the input account number, IBX code, cage and asset classification (Electrical, Mechanical).


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.assets_list import AssetsList
from equinix.services.smartviewv2.models.get_asset_classification_parameter import GetAssetClassificationParameter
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    account_no = 'account_no_example' # str | customer account number
    ibx = 'ibx_example' # str | ibx code
    classification = equinix.services.smartviewv2.GetAssetClassificationParameter() # GetAssetClassificationParameter | asset classification (Electrical, Mechanical)
    cages = ['cages_example'] # List[str] | cage unique space id to be used to filter the assets list assumed to be all cage unique space id if no value is sent. (optional)

    try:
        # Retrieve assets list information
        api_response = api_instance.get_asset(account_no, ibx, classification, cages=cages)
        print("The response of SmartViewAssetsAPIsApi->get_asset:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->get_asset: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| customer account number | 
 **ibx** | **str**| ibx code | 
 **classification** | [**GetAssetClassificationParameter**](.md)| asset classification (Electrical, Mechanical) | 
 **cages** | [**List[str]**](str.md)| cage unique space id to be used to filter the assets list assumed to be all cage unique space id if no value is sent. | [optional] 

### Return type

[**AssetsList**](AssetsList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Asset Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_asset_details**
> AssetDetailsGetResponse get_asset_details(account_no, ibx, classification, asset_id)

Retrieve details for an asset

This endpoint returns information about asset details including tag points lists for a given asset identifier.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.asset_details_get_response import AssetDetailsGetResponse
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    account_no = 'account_no_example' # str | customer account number
    ibx = 'ibx_example' # str | ibx code
    classification = 'classification_example' # str | asset classification (Electrical, Mechanical)
    asset_id = 'asset_id_example' # str | asset id

    try:
        # Retrieve details for an asset
        api_response = api_instance.get_asset_details(account_no, ibx, classification, asset_id)
        print("The response of SmartViewAssetsAPIsApi->get_asset_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->get_asset_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| customer account number | 
 **ibx** | **str**| ibx code | 
 **classification** | **str**| asset classification (Electrical, Mechanical) | 
 **asset_id** | **str**| asset id | 

### Return type

[**AssetDetailsGetResponse**](AssetDetailsGetResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Asset Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_current_tag_point**
> TagPointData get_current_tag_point(account_no, ibx, tagid)

Retrieve latest tag point data

This endpoint fetches and provides the most recent tag point information for a given tag identifier.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.tag_point_data import TagPointData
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    account_no = 'account_no_example' # str | customer account number
    ibx = 'ibx_example' # str | ibx code
    tagid = 'tagid_example' # str | tag id is the unique identifier for the tag point

    try:
        # Retrieve latest tag point data
        api_response = api_instance.get_current_tag_point(account_no, ibx, tagid)
        print("The response of SmartViewAssetsAPIsApi->get_current_tag_point:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->get_current_tag_point: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| customer account number | 
 **ibx** | **str**| ibx code | 
 **tagid** | **str**| tag id is the unique identifier for the tag point | 

### Return type

[**TagPointData**](TagPointData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | the current tag point data |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_asset_details**
> AssetDetailsResponse post_asset_details(asset_details_request)

Retrieve asset details

This endpoint returns information about assets details including the assets tag points list for the given multiple asset identifiers.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.asset_details_request import AssetDetailsRequest
from equinix.services.smartviewv2.models.asset_details_response import AssetDetailsResponse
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    asset_details_request = equinix.services.smartviewv2.AssetDetailsRequest() # AssetDetailsRequest | request schema

    try:
        # Retrieve asset details
        api_response = api_instance.post_asset_details(asset_details_request)
        print("The response of SmartViewAssetsAPIsApi->post_asset_details:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->post_asset_details: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **asset_details_request** | [**AssetDetailsRequest**](AssetDetailsRequest.md)| request schema | 

### Return type

[**AssetDetailsResponse**](AssetDetailsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Asset Details response object |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_current_tag_point**
> TagPointData post_current_tag_point(current_tag_point_request)

Retrieve current tag points data

This endpoint fetches the latest read values for given tag points using given tag identifiers.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.current_tag_point_request import CurrentTagPointRequest
from equinix.services.smartviewv2.models.tag_point_data import TagPointData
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    current_tag_point_request = equinix.services.smartviewv2.CurrentTagPointRequest() # CurrentTagPointRequest | request schema

    try:
        # Retrieve current tag points data
        api_response = api_instance.post_current_tag_point(current_tag_point_request)
        print("The response of SmartViewAssetsAPIsApi->post_current_tag_point:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->post_current_tag_point: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **current_tag_point_request** | [**CurrentTagPointRequest**](CurrentTagPointRequest.md)| request schema | 

### Return type

[**TagPointData**](TagPointData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | data for tag points based on input payload |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_asset**
> Assets search_asset(account_no, ibx, search_string)

Search for Assets matching the identifiers

This endpoint is used to search for assets using wild card search patterns matching the asset identifier.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.assets import Assets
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
    api_instance = equinix.services.smartviewv2.SmartViewAssetsAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code
    search_string = 'search_string_example' # str | Search String

    try:
        # Search for Assets matching the identifiers
        api_response = api_instance.search_asset(account_no, ibx, search_string)
        print("The response of SmartViewAssetsAPIsApi->search_asset:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewAssetsAPIsApi->search_asset: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | 
 **search_string** | **str**| Search String | 

### Return type

[**Assets**](Assets.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Asset Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

