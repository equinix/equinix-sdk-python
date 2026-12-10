# equinix.services.workvisitv1.WorkvisitApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_location**](WorkvisitApi.md#get_location) | **GET** /v1/orders/workvisit/locations | Get Work visit Locations
[**work_visit_order**](WorkvisitApi.md#work_visit_order) | **POST** /v1/orders/workvisit | Schedule Work Visit


# **get_location**
> GetLocation200Response get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)

Get Work visit Locations

The Get work visit locations API returns all IBXs and related cages where the user has 'IBX Access Services Request' permission. The authorization token and content-type are the only headers that are passed to this API and a response is received based on the values passed.

### Example


```python
import equinix.services.workvisitv1
from equinix.services.workvisitv1.models.get_location200_response import GetLocation200Response
from equinix.services.workvisitv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.workvisitv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.workvisitv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.workvisitv1.WorkvisitApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    detail = False # bool | When enable this flag returns detailed permission with Cage & Cabinets. (optional) (default to False)
    ibxs = 'ibxs_example' # str | IBX Filter. Example: AM1, AM2 (optional)
    cages = 'cages_example' # str | Cage Filter. Example: AM1:0G:00EQ (optional)

    try:
        # Get Work visit Locations
        api_response = api_instance.get_location(authorization, detail=detail, ibxs=ibxs, cages=cages)
        print("The response of WorkvisitApi->get_location:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkvisitApi->get_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **detail** | **bool**| When enable this flag returns detailed permission with Cage &amp; Cabinets. | [optional] [default to False]
 **ibxs** | **str**| IBX Filter. Example: AM1, AM2 | [optional] 
 **cages** | **str**| Cage Filter. Example: AM1:0G:00EQ | [optional] 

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
**200** | Return list of Ibx, Cage, Cabinets where user has access to place Work Visit Order |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **work_visit_order**
> OrderItemResponse work_visit_order(authorization, body=body)

Schedule Work Visit

The Post work visit API creates a work visit request to grant IBX visitors access for up to two weeks. This can only be done under a user with 'IBX Access Services Request' permission.

### Example


```python
import equinix.services.workvisitv1
from equinix.services.workvisitv1.models.order_item_response import OrderItemResponse
from equinix.services.workvisitv1.models.work_visit_request import WorkVisitRequest
from equinix.services.workvisitv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.workvisitv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.workvisitv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.workvisitv1.WorkvisitApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer'.
    body = equinix.services.workvisitv1.WorkVisitRequest() # WorkVisitRequest |  (optional)

    try:
        # Schedule Work Visit
        api_response = api_instance.work_visit_order(authorization, body=body)
        print("The response of WorkvisitApi->work_visit_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkvisitApi->work_visit_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer&#39;. | 
 **body** | [**WorkVisitRequest**](WorkVisitRequest.md)|  | [optional] 

### Return type

[**OrderItemResponse**](OrderItemResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Order Created  |  -  |
**400** | Http Bad Request |  -  |
**403** | Http Authorization Error |  -  |
**500** | Http Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

