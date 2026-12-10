# equinix.services.smartviewv2.SmartViewEnvironmentAPIsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_current_environment_data**](SmartViewEnvironmentAPIsApi.md#get_current_environment_data) | **GET** /environment/v1/current | Retrieve current environmental data
[**get_sensor_readings**](SmartViewEnvironmentAPIsApi.md#get_sensor_readings) | **GET** /smartview/v2/environmental/ibxs/{ibx}/sensors/readings | Retrieve IBX sensors current readings
[**get_single_sensor_readings**](SmartViewEnvironmentAPIsApi.md#get_single_sensor_readings) | **GET** /smartview/v2/environmental/ibxs/{ibx}/sensors/{sensorId}/readings | Retrieve Single sensor current value(s)
[**get_trending_environment_data**](SmartViewEnvironmentAPIsApi.md#get_trending_environment_data) | **GET** /environment/v1/trending | Retrieve trending environmental data
[**list_current_environment_data**](SmartViewEnvironmentAPIsApi.md#list_current_environment_data) | **GET** /environment/v1/listCurrent | Retrieve a list of environmental data


# **get_current_environment_data**
> EnvironmentData get_current_environment_data(account_no, ibx, level_type, level_value)

Retrieve current environmental data

The API returns environment information on temperature and humidity from inputs (ibx, zone)

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.environment_data import EnvironmentData
from equinix.services.smartviewv2.models.get_current_environment_data_level_type_parameter import GetCurrentEnvironmentDataLevelTypeParameter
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
    api_instance = equinix.services.smartviewv2.SmartViewEnvironmentAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code
    level_type = equinix.services.smartviewv2.GetCurrentEnvironmentDataLevelTypeParameter() # GetCurrentEnvironmentDataLevelTypeParameter | Level Type
    level_value = 'CH2:1:06:ColoArea:1' # str | Identifies the location to query, depending on levelType. For IBX, the IBX code, for example CH2. For ZONE, the zone unique space ID, a colon-separated string in the format `<ibxCode>:<phase>:<floor>:<room>:<zone>`, for example CH2:1:06:ColoArea:1. The zone segment is optional; when there is no zone it is left empty and the trailing colon is kept, for example AM3:1:R1:RoofTop:.

    try:
        # Retrieve current environmental data
        api_response = api_instance.get_current_environment_data(account_no, ibx, level_type, level_value)
        print("The response of SmartViewEnvironmentAPIsApi->get_current_environment_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewEnvironmentAPIsApi->get_current_environment_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | 
 **level_type** | [**GetCurrentEnvironmentDataLevelTypeParameter**](.md)| Level Type | 
 **level_value** | **str**| Identifies the location to query, depending on levelType. For IBX, the IBX code, for example CH2. For ZONE, the zone unique space ID, a colon-separated string in the format &#x60;&lt;ibxCode&gt;:&lt;phase&gt;:&lt;floor&gt;:&lt;room&gt;:&lt;zone&gt;&#x60;, for example CH2:1:06:ColoArea:1. The zone segment is optional; when there is no zone it is left empty and the trailing colon is kept, for example AM3:1:R1:RoofTop:. | 

### Return type

[**EnvironmentData**](EnvironmentData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Environment Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_sensor_readings**
> SensorReadingsResponse get_sensor_readings(ibx, type=type, zone=zone, offset=offset, limit=limit)

Retrieve IBX sensors current readings

Returns current environmental (temperature and humidity) sensor readings for the given IBX code in a paginated way.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.sensor_readings_response import SensorReadingsResponse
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
    api_instance = equinix.services.smartviewv2.SmartViewEnvironmentAPIsApi(api_client)
    ibx = 'CH2' # str | IBX where the sensor is located.
    type = 'HUMIDITY' # str | Type of sensor data to display, e.g. specifying 'HUMIDITY' means only sensor readings with HUMIDITY value will be included (optional)
    zone = 'CH2:1:06:ColoArea:1' # str | Zone name. Adding this parameter limits the query to sensors in the specified zone (optional)
    offset = 0 # int | Results offset you want to retrieve (0..N) (optional) (default to 0)
    limit = 20 # int | Number of records to retrieve per request. (optional) (default to 20)

    try:
        # Retrieve IBX sensors current readings
        api_response = api_instance.get_sensor_readings(ibx, type=type, zone=zone, offset=offset, limit=limit)
        print("The response of SmartViewEnvironmentAPIsApi->get_sensor_readings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewEnvironmentAPIsApi->get_sensor_readings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ibx** | **str**| IBX where the sensor is located. | 
 **type** | **str**| Type of sensor data to display, e.g. specifying &#39;HUMIDITY&#39; means only sensor readings with HUMIDITY value will be included | [optional] 
 **zone** | **str**| Zone name. Adding this parameter limits the query to sensors in the specified zone | [optional] 
 **offset** | **int**| Results offset you want to retrieve (0..N) | [optional] [default to 0]
 **limit** | **int**| Number of records to retrieve per request. | [optional] [default to 20]

### Return type

[**SensorReadingsResponse**](SensorReadingsResponse.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_single_sensor_readings**
> SensorReading get_single_sensor_readings(ibx, sensor_id)

Retrieve Single sensor current value(s)

Returns current environmental sensor readings such as temperature and humidity for the given sensor ID and IBX code.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.sensor_reading import SensorReading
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
    api_instance = equinix.services.smartviewv2.SmartViewEnvironmentAPIsApi(api_client)
    ibx = 'SV2' # str | IBX where the sensor is located.
    sensor_id = 'CH2.Environmental.MbusColo3Mod5.MOD35.C3TS03' # str | Id of sensor to read.

    try:
        # Retrieve Single sensor current value(s)
        api_response = api_instance.get_single_sensor_readings(ibx, sensor_id)
        print("The response of SmartViewEnvironmentAPIsApi->get_single_sensor_readings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewEnvironmentAPIsApi->get_single_sensor_readings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ibx** | **str**| IBX where the sensor is located. | 
 **sensor_id** | **str**| Id of sensor to read. | 

### Return type

[**SensorReading**](SensorReading.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_trending_environment_data**
> TrendingEnvironmentData get_trending_environment_data(account_no, ibx, data_point, level_type, level_value, interval, from_date, to_date)

Retrieve trending environmental data

The API returns trending environment information (temperature and humidity) for input ibx, zone.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.get_current_environment_data_level_type_parameter import GetCurrentEnvironmentDataLevelTypeParameter
from equinix.services.smartviewv2.models.get_trending_environment_data_data_point_parameter import GetTrendingEnvironmentDataDataPointParameter
from equinix.services.smartviewv2.models.get_trending_environment_data_interval_parameter import GetTrendingEnvironmentDataIntervalParameter
from equinix.services.smartviewv2.models.trending_environment_data import TrendingEnvironmentData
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
    api_instance = equinix.services.smartviewv2.SmartViewEnvironmentAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code
    data_point = equinix.services.smartviewv2.GetTrendingEnvironmentDataDataPointParameter() # GetTrendingEnvironmentDataDataPointParameter | Data point
    level_type = equinix.services.smartviewv2.GetCurrentEnvironmentDataLevelTypeParameter() # GetCurrentEnvironmentDataLevelTypeParameter | Level Type
    level_value = 'CH2:1:06:ColoArea:1' # str | Identifies the location to query, depending on levelType. For IBX, the IBX code, for example CH2. For ZONE, the zone unique space ID, a colon-separated string in the format `<ibxCode>:<phase>:<floor>:<room>:<zone>`, for example CH2:1:06:ColoArea:1. The zone segment is optional; when there is no zone it is left empty and the trailing colon is kept, for example AM3:1:R1:RoofTop:.
    interval = equinix.services.smartviewv2.GetTrendingEnvironmentDataIntervalParameter() # GetTrendingEnvironmentDataIntervalParameter | Interval
    from_date = '2013-10-20T19:20:30+01:00' # datetime | Date in long
    to_date = '2013-10-20T19:20:30+01:00' # datetime | Date in long

    try:
        # Retrieve trending environmental data
        api_response = api_instance.get_trending_environment_data(account_no, ibx, data_point, level_type, level_value, interval, from_date, to_date)
        print("The response of SmartViewEnvironmentAPIsApi->get_trending_environment_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewEnvironmentAPIsApi->get_trending_environment_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | 
 **data_point** | [**GetTrendingEnvironmentDataDataPointParameter**](.md)| Data point | 
 **level_type** | [**GetCurrentEnvironmentDataLevelTypeParameter**](.md)| Level Type | 
 **level_value** | **str**| Identifies the location to query, depending on levelType. For IBX, the IBX code, for example CH2. For ZONE, the zone unique space ID, a colon-separated string in the format &#x60;&lt;ibxCode&gt;:&lt;phase&gt;:&lt;floor&gt;:&lt;room&gt;:&lt;zone&gt;&#x60;, for example CH2:1:06:ColoArea:1. The zone segment is optional; when there is no zone it is left empty and the trailing colon is kept, for example AM3:1:R1:RoofTop:. | 
 **interval** | [**GetTrendingEnvironmentDataIntervalParameter**](.md)| Interval | 
 **from_date** | **datetime**| Date in long | 
 **to_date** | **datetime**| Date in long | 

### Return type

[**TrendingEnvironmentData**](TrendingEnvironmentData.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Trending Environment Data Response |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_current_environment_data**
> EnvironmentDataResponse list_current_environment_data(account_no, ibx, level_type)

Retrieve a list of environmental data

The API returns environment info (humidity and temperature) for all the values for input level type IBX, ZONE.

### Example

* Bearer (token generated from /v1/auth/satoken endpoint) Authentication (BearerAuth):

```python
import equinix.services.smartviewv2
from equinix.services.smartviewv2.models.environment_data_response import EnvironmentDataResponse
from equinix.services.smartviewv2.models.get_current_environment_data_level_type_parameter import GetCurrentEnvironmentDataLevelTypeParameter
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
    api_instance = equinix.services.smartviewv2.SmartViewEnvironmentAPIsApi(api_client)
    account_no = 'account_no_example' # str | Customer Account Number
    ibx = 'ibx_example' # str | IBX Code
    level_type = equinix.services.smartviewv2.GetCurrentEnvironmentDataLevelTypeParameter() # GetCurrentEnvironmentDataLevelTypeParameter | Level Type

    try:
        # Retrieve a list of environmental data
        api_response = api_instance.list_current_environment_data(account_no, ibx, level_type)
        print("The response of SmartViewEnvironmentAPIsApi->list_current_environment_data:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartViewEnvironmentAPIsApi->list_current_environment_data: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_no** | **str**| Customer Account Number | 
 **ibx** | **str**| IBX Code | 
 **level_type** | [**GetCurrentEnvironmentDataLevelTypeParameter**](.md)| Level Type | 

### Return type

[**EnvironmentDataResponse**](EnvironmentDataResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Environment Details |  -  |
**0** | Unexpected error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

