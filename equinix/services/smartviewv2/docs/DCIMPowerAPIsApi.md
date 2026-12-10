# equinix.services.smartviewv2.DCIMPowerAPIsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_current_power_data**](DCIMPowerAPIsApi.md#get_current_power_data) | **GET** /power/v1/current | Retrieve current power consumption data
[**get_trending_power_data**](DCIMPowerAPIsApi.md#get_trending_power_data) | **GET** /power/v1/trending | Retrieve Trending Power Data.
[**post_current_power_data**](DCIMPowerAPIsApi.md#post_current_power_data) | **POST** /power/v1/current | Retrieve current power consumption data


# **get_current_power_data**
> PowerData get_current_power_data(account_no, ibx, level_type, level_value)

Retrieve current power consumption data

This powerData endpoint returns current power consumption info for input ibx, cage, cabinet, circuit.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_current_power_data_level_type_parameter import GetCurrentPowerDataLevelTypeParameter
from equinix.services.smartviewv2.models.power_data import PowerData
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
    api_instance = equinix.services.smartviewv2.DCIMPowerAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code
    level_type = equinix.services.smartviewv2.GetCurrentPowerDataLevelTypeParameter() # GetCurrentPowerDataLevelTypeParameter | level type allowed value [ibx|cage|cabinet|circuit]
    level_value = 'level_value_example' # str | level value - ibx code, cage unique space id, cabinet unique space id, serial number for level type ibx, cage, cabinet, circuit respectively.

    try:
        # Retrieve current power consumption data
        api_response = api_instance.get_current_power_data(account_no, ibx, level_type, level_value)
        print("The response of DCIMPowerAPIsApi->get_current_power_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DCIMPowerAPIsApi->get_current_power_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | 
 **level_type** | [**GetCurrentPowerDataLevelTypeParameter**](.md)| level type allowed value [ibx|cage|cabinet|circuit] | 
 **level_value** | **str**| level value - ibx code, cage unique space id, cabinet unique space id, serial number for level type ibx, cage, cabinet, circuit respectively. | 

### Return type

[**PowerData**](PowerData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Valid Response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trending_power_data**
> TrendingPowerData get_trending_power_data(account_no, ibx, level_type, level_value, interval, from_date, to_date)

Retrieve Trending Power Data.

Returns historical trending power draw kVA data for input ibx, cage, cabinet, circuit.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_current_power_data_level_type_parameter import GetCurrentPowerDataLevelTypeParameter
from equinix.services.smartviewv2.models.trending_power_data import TrendingPowerData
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
    api_instance = equinix.services.smartviewv2.DCIMPowerAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code
    level_type = equinix.services.smartviewv2.GetCurrentPowerDataLevelTypeParameter() # GetCurrentPowerDataLevelTypeParameter | [ibx|cage|cabinet|circuit]
    level_value = 'level_value_example' # str | ibx code, cage unique space id, cabinet unique space id and serial number for level type ibx, cage, cabinet and circuit respectively.
    interval = 'interval_example' # str | [recording|1d]
    from_date = 'from_date_example' # str | timestamp expected to be epoch long (milliseconds). recording data is available for up to 7 days. 1d data is available for up to 1 year.
    to_date = 'to_date_example' # str | timestamp expected to be epoch long (milliseconds). recording data is available for up to 7 days. 1d data is available for up to 1 year.

    try:
        # Retrieve Trending Power Data.
        api_response = api_instance.get_trending_power_data(account_no, ibx, level_type, level_value, interval, from_date, to_date)
        print("The response of DCIMPowerAPIsApi->get_trending_power_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DCIMPowerAPIsApi->get_trending_power_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | 
 **level_type** | [**GetCurrentPowerDataLevelTypeParameter**](.md)| [ibx|cage|cabinet|circuit] | 
 **level_value** | **str**| ibx code, cage unique space id, cabinet unique space id and serial number for level type ibx, cage, cabinet and circuit respectively. | 
 **interval** | **str**| [recording|1d] | 
 **from_date** | **str**| timestamp expected to be epoch long (milliseconds). recording data is available for up to 7 days. 1d data is available for up to 1 year. | 
 **to_date** | **str**| timestamp expected to be epoch long (milliseconds). recording data is available for up to 7 days. 1d data is available for up to 1 year. | 

### Return type

[**TrendingPowerData**](TrendingPowerData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Valid Response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_current_power_data**
> PowerDataResponseIBX post_current_power_data(power_current_post_request)

Retrieve current power consumption data

This powerdata endpoint returns power consumption info for all values of input level type ibx, cage, cabinet or circuit.


### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.power_current_post_request import PowerCurrentPostRequest
from equinix.services.smartviewv2.models.power_data_response_ibx import PowerDataResponseIBX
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
    api_instance = equinix.services.smartviewv2.DCIMPowerAPIsApi(api_client)
    power_current_post_request = equinix.services.smartviewv2.PowerCurrentPostRequest() # PowerCurrentPostRequest | request payload

    try:
        # Retrieve current power consumption data
        api_response = api_instance.post_current_power_data(power_current_post_request)
        print("The response of DCIMPowerAPIsApi->post_current_power_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DCIMPowerAPIsApi->post_current_power_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **power_current_post_request** | [**PowerCurrentPostRequest**](PowerCurrentPostRequest.md)| request payload | 

### Return type

[**PowerDataResponseIBX**](PowerDataResponseIBX.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Valid Response |  -  |
**0** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

