# equinix.services.internetaccessv1.AttributeEligibilityApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_customer_route_configurations**](AttributeEligibilityApi.md#get_customer_route_configurations) | **GET** /internetAccess/v1/customerRouteConfigurations | Customer Route Configuration API Endpoint
[**get_dedicated_bandwidth_configurations**](AttributeEligibilityApi.md#get_dedicated_bandwidth_configurations) | **GET** /internetAccess/v1/dedicatedBandwidthConfigurations | Dedicated Bandwidth Attribute Eligibility API Endpoint
[**get_dedicated_port_default_configurations_page**](AttributeEligibilityApi.md#get_dedicated_port_default_configurations_page) | **GET** /internetAccess/v1/dedicatedPortDefaultConfigurations | Dedicated port default configurations API Endpoint
[**get_port_configurations**](AttributeEligibilityApi.md#get_port_configurations) | **GET** /internetAccess/v1/portConfigurations | Dedicated Port Attribute Eligibility API Endpoint
[**get_routing_configurations**](AttributeEligibilityApi.md#get_routing_configurations) | **GET** /internetAccess/v1/routingProtocolConfigurations | Routing Protocol Attribute Eligibility API Endpoint
[**get_virtual_bandwidth_configurations**](AttributeEligibilityApi.md#get_virtual_bandwidth_configurations) | **GET** /internetAccess/v1/virtualBandwidthConfigurations | Virtual Bandwidth Attribute Eligibility API Endpoint
[**get_virtual_connection_default_configurations**](AttributeEligibilityApi.md#get_virtual_connection_default_configurations) | **GET** /internetAccess/v1/virtualConnectionDefaultConfigurations | Virtual Connection Default Configuration Attribute Eligibility API Endpoint


# **get_customer_route_configurations**
> CustomerRouteConfigurationPage get_customer_route_configurations(use_case, offset=offset, limit=limit, type=type, routing_protocol_type=routing_protocol_type)

Customer Route Configuration API Endpoint

Get customer route configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.customer_route_configuration_page import CustomerRouteConfigurationPage
from equinix.services.internetaccessv1.models.get_customer_route_configurations_routing_protocol_type_parameter import GetCustomerRouteConfigurationsRoutingProtocolTypeParameter
from equinix.services.internetaccessv1.models.get_routing_configurations_use_case_parameter import GetRoutingConfigurationsUseCaseParameter
from equinix.services.internetaccessv1.models.product_catalog_redundancy import ProductCatalogRedundancy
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    use_case = equinix.services.internetaccessv1.GetRoutingConfigurationsUseCaseParameter() # GetRoutingConfigurationsUseCaseParameter | Use case
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)
    type = equinix.services.internetaccessv1.ProductCatalogRedundancy() # ProductCatalogRedundancy | Type of Equinix Internet Access Service (optional)
    routing_protocol_type = equinix.services.internetaccessv1.GetCustomerRouteConfigurationsRoutingProtocolTypeParameter() # GetCustomerRouteConfigurationsRoutingProtocolTypeParameter | Type of Routing Protocol (optional)

    try:
        # Customer Route Configuration API Endpoint
        api_response = api_instance.get_customer_route_configurations(use_case, offset=offset, limit=limit, type=type, routing_protocol_type=routing_protocol_type)
        print("The response of AttributeEligibilityApi->get_customer_route_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_customer_route_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **use_case** | [**GetRoutingConfigurationsUseCaseParameter**](.md)| Use case | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]
 **type** | [**ProductCatalogRedundancy**](.md)| Type of Equinix Internet Access Service | [optional] 
 **routing_protocol_type** | [**GetCustomerRouteConfigurationsRoutingProtocolTypeParameter**](.md)| Type of Routing Protocol | [optional] 

### Return type

[**CustomerRouteConfigurationPage**](CustomerRouteConfigurationPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_dedicated_bandwidth_configurations**
> DedicatedBandwidthConfigurationPage get_dedicated_bandwidth_configurations(use_case, connection_aside_access_point_port_physical_port_speed=connection_aside_access_point_port_physical_port_speed, billing=billing, offset=offset, limit=limit)

Dedicated Bandwidth Attribute Eligibility API Endpoint

Get dedicated bandwidth configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.dedicated_bandwidth_configuration_page import DedicatedBandwidthConfigurationPage
from equinix.services.internetaccessv1.models.get_dedicated_bandwidth_configurations_billing_parameter import GetDedicatedBandwidthConfigurationsBillingParameter
from equinix.services.internetaccessv1.models.get_routing_configurations_use_case_parameter import GetRoutingConfigurationsUseCaseParameter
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    use_case = equinix.services.internetaccessv1.GetRoutingConfigurationsUseCaseParameter() # GetRoutingConfigurationsUseCaseParameter | Use case
    connection_aside_access_point_port_physical_port_speed = 56 # int | ASide access point physical port speed (Mbps), i.e. 1000, 10000, 100000 (optional)
    billing = equinix.services.internetaccessv1.GetDedicatedBandwidthConfigurationsBillingParameter() # GetDedicatedBandwidthConfigurationsBillingParameter | Billing type (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Dedicated Bandwidth Attribute Eligibility API Endpoint
        api_response = api_instance.get_dedicated_bandwidth_configurations(use_case, connection_aside_access_point_port_physical_port_speed=connection_aside_access_point_port_physical_port_speed, billing=billing, offset=offset, limit=limit)
        print("The response of AttributeEligibilityApi->get_dedicated_bandwidth_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_dedicated_bandwidth_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **use_case** | [**GetRoutingConfigurationsUseCaseParameter**](.md)| Use case | 
 **connection_aside_access_point_port_physical_port_speed** | **int**| ASide access point physical port speed (Mbps), i.e. 1000, 10000, 100000 | [optional] 
 **billing** | [**GetDedicatedBandwidthConfigurationsBillingParameter**](.md)| Billing type | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**DedicatedBandwidthConfigurationPage**](DedicatedBandwidthConfigurationPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_dedicated_port_default_configurations_page**
> DedicatedPortDefaultConfigurationsPage get_dedicated_port_default_configurations_page(connection_aside_access_point_location_ibx, offset=offset, limit=limit)

Dedicated port default configurations API Endpoint

Get dedicated port default configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.dedicated_port_default_configurations_page import DedicatedPortDefaultConfigurationsPage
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    connection_aside_access_point_location_ibx = 'WA1' # str | ASide access point location IBX
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Dedicated port default configurations API Endpoint
        api_response = api_instance.get_dedicated_port_default_configurations_page(connection_aside_access_point_location_ibx, offset=offset, limit=limit)
        print("The response of AttributeEligibilityApi->get_dedicated_port_default_configurations_page:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_dedicated_port_default_configurations_page: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_aside_access_point_location_ibx** | **str**| ASide access point location IBX | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**DedicatedPortDefaultConfigurationsPage**](DedicatedPortDefaultConfigurationsPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_port_configurations**
> PortConfigurationPage get_port_configurations(connection_aside_access_point_port_location_ibx, use_case, offset=offset, limit=limit)

Dedicated Port Attribute Eligibility API Endpoint

Get port configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_routing_configurations_use_case_parameter import GetRoutingConfigurationsUseCaseParameter
from equinix.services.internetaccessv1.models.port_configuration_page import PortConfigurationPage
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    connection_aside_access_point_port_location_ibx = 'WA1' # str | ASide access point port location IBX
    use_case = equinix.services.internetaccessv1.GetRoutingConfigurationsUseCaseParameter() # GetRoutingConfigurationsUseCaseParameter | Use case
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Dedicated Port Attribute Eligibility API Endpoint
        api_response = api_instance.get_port_configurations(connection_aside_access_point_port_location_ibx, use_case, offset=offset, limit=limit)
        print("The response of AttributeEligibilityApi->get_port_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_port_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_aside_access_point_port_location_ibx** | **str**| ASide access point port location IBX | 
 **use_case** | [**GetRoutingConfigurationsUseCaseParameter**](.md)| Use case | 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**PortConfigurationPage**](PortConfigurationPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_routing_configurations**
> RoutingProtocolConfigurationPage get_routing_configurations(use_case, type=type, offset=offset, limit=limit)

Routing Protocol Attribute Eligibility API Endpoint

Get routing protocol configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_routing_configurations_use_case_parameter import GetRoutingConfigurationsUseCaseParameter
from equinix.services.internetaccessv1.models.product_catalog_redundancy import ProductCatalogRedundancy
from equinix.services.internetaccessv1.models.routing_protocol_configuration_page import RoutingProtocolConfigurationPage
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    use_case = equinix.services.internetaccessv1.GetRoutingConfigurationsUseCaseParameter() # GetRoutingConfigurationsUseCaseParameter | Use case
    type = equinix.services.internetaccessv1.ProductCatalogRedundancy() # ProductCatalogRedundancy | Port type (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Routing Protocol Attribute Eligibility API Endpoint
        api_response = api_instance.get_routing_configurations(use_case, type=type, offset=offset, limit=limit)
        print("The response of AttributeEligibilityApi->get_routing_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_routing_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **use_case** | [**GetRoutingConfigurationsUseCaseParameter**](.md)| Use case | 
 **type** | [**ProductCatalogRedundancy**](.md)| Port type | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**RoutingProtocolConfigurationPage**](RoutingProtocolConfigurationPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_virtual_bandwidth_configurations**
> VirtualBandwidthConfigurationPage get_virtual_bandwidth_configurations(use_case, billing=billing, offset=offset, limit=limit)

Virtual Bandwidth Attribute Eligibility API Endpoint

Get virtual bandwidth configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.get_dedicated_bandwidth_configurations_billing_parameter import GetDedicatedBandwidthConfigurationsBillingParameter
from equinix.services.internetaccessv1.models.get_routing_configurations_use_case_parameter import GetRoutingConfigurationsUseCaseParameter
from equinix.services.internetaccessv1.models.virtual_bandwidth_configuration_page import VirtualBandwidthConfigurationPage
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    use_case = equinix.services.internetaccessv1.GetRoutingConfigurationsUseCaseParameter() # GetRoutingConfigurationsUseCaseParameter | Use case
    billing = equinix.services.internetaccessv1.GetDedicatedBandwidthConfigurationsBillingParameter() # GetDedicatedBandwidthConfigurationsBillingParameter | Billing type (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Virtual Bandwidth Attribute Eligibility API Endpoint
        api_response = api_instance.get_virtual_bandwidth_configurations(use_case, billing=billing, offset=offset, limit=limit)
        print("The response of AttributeEligibilityApi->get_virtual_bandwidth_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_virtual_bandwidth_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **use_case** | [**GetRoutingConfigurationsUseCaseParameter**](.md)| Use case | 
 **billing** | [**GetDedicatedBandwidthConfigurationsBillingParameter**](.md)| Billing type | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**VirtualBandwidthConfigurationPage**](VirtualBandwidthConfigurationPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_virtual_connection_default_configurations**
> VirtualConnectionDefaultConfigurationPage get_virtual_connection_default_configurations(connection_aside_access_point_location_ibx, connection_aside_access_point_location_metro_code=connection_aside_access_point_location_metro_code, offset=offset, limit=limit)

Virtual Connection Default Configuration Attribute Eligibility API Endpoint

Get virtual connection default configurations

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.internetaccessv1
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_page import VirtualConnectionDefaultConfigurationPage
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
    api_instance = equinix.services.internetaccessv1.AttributeEligibilityApi(api_client)
    connection_aside_access_point_location_ibx = 'WA1' # str | Access point IBX code
    connection_aside_access_point_location_metro_code = 'connection_aside_access_point_location_metro_code_example' # str | Access point Metro code (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 50 # int | Max number of returned results (optional) (default to 50)

    try:
        # Virtual Connection Default Configuration Attribute Eligibility API Endpoint
        api_response = api_instance.get_virtual_connection_default_configurations(connection_aside_access_point_location_ibx, connection_aside_access_point_location_metro_code=connection_aside_access_point_location_metro_code, offset=offset, limit=limit)
        print("The response of AttributeEligibilityApi->get_virtual_connection_default_configurations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttributeEligibilityApi->get_virtual_connection_default_configurations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_aside_access_point_location_ibx** | **str**| Access point IBX code | 
 **connection_aside_access_point_location_metro_code** | **str**| Access point Metro code | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Max number of returned results | [optional] [default to 50]

### Return type

[**VirtualConnectionDefaultConfigurationPage**](VirtualConnectionDefaultConfigurationPage.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Ok |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

