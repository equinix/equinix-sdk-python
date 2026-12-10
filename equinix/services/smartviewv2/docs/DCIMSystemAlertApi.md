# equinix.services.smartviewv2.DCIMSystemAlertApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_alerts**](DCIMSystemAlertApi.md#get_alerts) | **POST** /smartview/v2/systemAlerts/search | System alerts search
[**post_alerts**](DCIMSystemAlertApi.md#post_alerts) | **GET** /smartview/v2/systemAlerts/search | System alerts search


# **get_alerts**
> PaginatedResponseAlertReadModel get_alerts(search_request)

System alerts search

This endpoint returns all system alerts in a paginated way
allows narrowing returned results by submitting additional search filters.

Allowed search filters:
<table>
  <tr>
    <th>Property</th>
    <th>Operator</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/status</td>
    <td>=, IN</td>
    <td>Alert status, INACTIVE or ACTIVE</td>
  </tr>
  <tr>
    <td>/assetTagUid</td>
    <td>=, IN</td>
    <td>Asset tag point unique id, example: PA8A.CB-CRITICAL-DB2:tripped</td>
  </tr>
  <tr>
    <td>/assetTagDisplayName</td>
    <td>=, IN</td>
    <td>Active tag reading display value, example: ALARM</td>
  </tr>
  <tr>
    <td>/configuration/thresholdType</td>
    <td>=, IN</td>
    <td>Example: DIGITAL</td>
  </tr>
  <tr>
    <td>/configuration/conditionName</td>
    <td>=, IN</td>
    <td>Name given to the alarm condition. Example: ALARM</td>
  </tr>
  <tr>
    <td>/asset/ibx</td>
    <td>=, IN</td>
    <td>Name of the IBX for which data is being requested, example: PA8A</td>
  </tr>
  <tr>
    <td>/asset/assetUid</td>
    <td>=, IN, LIKE</td>
    <td>Asset unique ID, example: PA8A.CB-CRITICAL-DB2:tripped#DIGITAL:ALARM</td>
  </tr>
  <tr>
    <td>/activeProcessing/edgeCollectedOn</td>
    <td>=, >=, <=</td>
    <td>When tag reading was collected on source, example: 2022-09-23T13:40:53.449276Z</td>
  </tr>
  <tr>
    <td>/asset/assetUnderMaintenance</td>
    <td>=, IN</td>
    <td>Asset was under maintenance during alert processing, example: false</td>
  </tr>
  <tr>
    <td>/asset/assetType</td>
    <td>=, IN</td>
    <td>Indicates the template name for the asset, example: Circuit Breaker with Metering</td>
  </tr>
  <tr>
    <td>/asset/assetClassification</td>
    <td>=, IN</td>
    <td>The class of assets this asset belongs to. Asset classification is electrical or mechanical, example: Electrical</td>
  </tr>
</table>

Allowed search request sort options:
- /status
- /assetTagUid
- /assetTagDisplayName
- /configuration/thresholdType
- /configuration/conditionName
- /asset/ibx
- /asset/assetUid
- /activeProcessing/edgeCollectedOn
- /asset/assetUnderMaintenance
- /asset/assetType
- /asset/assetClassification


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.paginated_response_alert_read_model import PaginatedResponseAlertReadModel
from equinix.services.smartviewv2.models.search_request import SearchRequest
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
    api_instance = equinix.services.smartviewv2.DCIMSystemAlertApi(api_client)
    search_request = equinix.services.smartviewv2.SearchRequest() # SearchRequest | 

    try:
        # System alerts search
        api_response = api_instance.get_alerts(search_request)
        print("The response of DCIMSystemAlertApi->get_alerts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DCIMSystemAlertApi->get_alerts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_request** | [**SearchRequest**](SearchRequest.md)|  | 

### Return type

[**PaginatedResponseAlertReadModel**](PaginatedResponseAlertReadModel.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**403** | Forbidden |  -  |
**422** | Unprocessable entity |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_alerts**
> PaginatedResponseAlertReadModel post_alerts(limit, offset, status=status, asset_classification=asset_classification, edge_collected_on=edge_collected_on)

System alerts search

This endpoint returns all system alerts in a paginated way
allows narrowing returned results by submitting additional search filters.

Allowed search filters.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.paginated_response_alert_read_model import PaginatedResponseAlertReadModel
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
    api_instance = equinix.services.smartviewv2.DCIMSystemAlertApi(api_client)
    limit = 100 # int | Number of records to retrieve per request.
    offset = 0 # int | Record Number you want start to retrieve from (0..N)
    status = 'ACTIVE' # str | Alert status - ACTIVE or INACTIVE (optional)
    asset_classification = 'Mechanical' # str | The class of assets this asset belongs to - Mechanical/Electrical/Environmental (optional)
    edge_collected_on = '2023-11-30T05:08:39.345Z' # str | Returns the alarms after the passed time (optional)

    try:
        # System alerts search
        api_response = api_instance.post_alerts(limit, offset, status=status, asset_classification=asset_classification, edge_collected_on=edge_collected_on)
        print("The response of DCIMSystemAlertApi->post_alerts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DCIMSystemAlertApi->post_alerts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Number of records to retrieve per request. | 
 **offset** | **int**| Record Number you want start to retrieve from (0..N) | 
 **status** | **str**| Alert status - ACTIVE or INACTIVE | [optional] 
 **asset_classification** | **str**| The class of assets this asset belongs to - Mechanical/Electrical/Environmental | [optional] 
 **edge_collected_on** | **str**| Returns the alarms after the passed time | [optional] 

### Return type

[**PaginatedResponseAlertReadModel**](PaginatedResponseAlertReadModel.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**422** | Unprocessable entity |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

