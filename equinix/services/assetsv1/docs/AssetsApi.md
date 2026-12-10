# equinix.services.assetsv1.AssetsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_asset_by_id**](AssetsApi.md#get_asset_by_id) | **GET** /v1/assets/{assetId} | Get details of an asset
[**search_assets**](AssetsApi.md#search_assets) | **POST** /v1/assets/search | Search permissible assets


# **get_asset_by_id**
> Asset get_asset_by_id(authorization, asset_id)

Get details of an asset

The Get assets by Id API returns all details for a specific asset from its identification number. The authorization token and content-type are the only headers that are passed to this API and a response is received based on the values passed.

### Example


```python
import equinix.services.assetsv1
from equinix.services.assetsv1.models.asset import Asset
from equinix.services.assetsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.assetsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.assetsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.assetsv1.AssetsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.
    asset_id = 'asset_id_example' # str | {assetId} identification number

    try:
        # Get details of an asset
        api_response = api_instance.get_asset_by_id(authorization, asset_id)
        print("The response of AssetsApi->get_asset_by_id:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AssetsApi->get_asset_by_id: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 
 **asset_id** | **str**| {assetId} identification number | 

### Return type

[**Asset**](Asset.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Assets search response |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal server error |  -  |
**503** | System unavaiable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_assets**
> AssetsSearchResponse search_assets(authorization, sorts=sorts, source=source, q=q, exact_match=exact_match, offset=offset, limit=limit, body=body)

Search permissible assets

The POST assets API returns all assets for a specific asset from search form. The authorization token and content-type are the only headers that are passed to this API and a response is received based on the values passed.

### Example


```python
import equinix.services.assetsv1
from equinix.services.assetsv1.models.assets_search_request import AssetsSearchRequest
from equinix.services.assetsv1.models.assets_search_response import AssetsSearchResponse
from equinix.services.assetsv1.models.search_assets_sorts_parameter_inner import SearchAssetsSortsParameterInner
from equinix.services.assetsv1.models.search_assets_source_parameter_inner import SearchAssetsSourceParameterInner
from equinix.services.assetsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.assetsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.assetsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.assetsv1.AssetsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.
    sorts = [equinix.services.assetsv1.SearchAssetsSortsParameterInner()] # List[SearchAssetsSortsParameterInner] | Sort fields  (optional)
    source = [equinix.services.assetsv1.SearchAssetsSourceParameterInner()] # List[SearchAssetsSourceParameterInner] | \"q\" parameter will be searched in these fields, by default search will performed on all fields (optional)
    q = 'q_example' # str | To support add a keyword, free text search on source fields. Min 3 character for efficient search results. (optional)
    exact_match = True # bool | flag determines the q should be Exact match or partial match, By default flag is false (optional)
    offset = 56 # int | The start index from which the list is created. (optional)
    limit = 56 # int | Number of entries in response. (optional)
    body = equinix.services.assetsv1.AssetsSearchRequest() # AssetsSearchRequest |  (optional)

    try:
        # Search permissible assets
        api_response = api_instance.search_assets(authorization, sorts=sorts, source=source, q=q, exact_match=exact_match, offset=offset, limit=limit, body=body)
        print("The response of AssetsApi->search_assets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AssetsApi->search_assets: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 
 **sorts** | [**List[SearchAssetsSortsParameterInner]**](SearchAssetsSortsParameterInner.md)| Sort fields  | [optional] 
 **source** | [**List[SearchAssetsSourceParameterInner]**](SearchAssetsSourceParameterInner.md)| \&quot;q\&quot; parameter will be searched in these fields, by default search will performed on all fields | [optional] 
 **q** | **str**| To support add a keyword, free text search on source fields. Min 3 character for efficient search results. | [optional] 
 **exact_match** | **bool**| flag determines the q should be Exact match or partial match, By default flag is false | [optional] 
 **offset** | **int**| The start index from which the list is created. | [optional] 
 **limit** | **int**| Number of entries in response. | [optional] 
 **body** | [**AssetsSearchRequest**](AssetsSearchRequest.md)|  | [optional] 

### Return type

[**AssetsSearchResponse**](AssetsSearchResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Assets search response |  -  |
**403** | Forbidden |  -  |
**500** | Internal server error |  -  |
**503** | System unavaiable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

