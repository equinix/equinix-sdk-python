# equinix.services.fabricv4.PortsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_to_lag**](PortsApi.md#add_to_lag) | **POST** /fabric/v4/ports/{portId}/physicalPorts/bulk | Add to Lag
[**create_port**](PortsApi.md#create_port) | **POST** /fabric/v4/ports | Create Port
[**delete_port**](PortsApi.md#delete_port) | **DELETE** /fabric/v4/ports/{portId} | Delete Port
[**get_port_by_uuid**](PortsApi.md#get_port_by_uuid) | **GET** /fabric/v4/ports/{portId} | Get Port by ID
[**get_ports**](PortsApi.md#get_ports) | **GET** /fabric/v4/ports | Get All Ports
[**get_vlans**](PortsApi.md#get_vlans) | **GET** /fabric/v4/ports/{portUuid}/linkProtocols | Get Vlans
[**search_ports**](PortsApi.md#search_ports) | **POST** /fabric/v4/ports/search | Search Ports
[**update_port_by_uuid**](PortsApi.md#update_port_by_uuid) | **PATCH** /fabric/v4/ports/{portId} | Update Port by ID


# **add_to_lag**
> AllPhysicalPortsResponse add_to_lag(port_id, bulk_physical_port)

Add to Lag

Add Physical Ports to Virtual Port.<font color="red"> <sup color='red'>Preview</sup></font>

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.all_physical_ports_response import AllPhysicalPortsResponse
from equinix.services.fabricv4.models.bulk_physical_port import BulkPhysicalPort
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Port UUID
    bulk_physical_port = {"data":[{"type":"XF_PHYSICAL_PORT","demarcationPoint":{"ibx":"AM1","cabinetUniqueSpaceId":"AM1:02:032575:0105","cageUniqueSpaceId":"AM1:02:032575","patchPanel":"PP:0105:1260379","patchPanelPortA":"14","patchPanelPortB":"15","connectorType":"LC"},"account":{"accountNumber":17829},"order":{"purchaseOrder":{"number":"156576","amount":"10","startDate":"2018-06-11T22:25:52.206Z","endDate":"2018-07-11T22:25:52.206Z","type":"NEW"},"signature":{"signatory":"DELEGATE","delegate":{"firstName":"John","lastName":"Doe","email":"john.doe@company.com"}}},"notifications":[{"registeredUsers":["jaguarsuser-port-order"],"type":"NOTIFICATION"}]},{"type":"XF_PHYSICAL_PORT","account":{"accountNumber":17829},"demarcationPoint":{"ibx":"AM1","cabinetUniqueSpaceId":"AM1:02:032575:0105","cageUniqueSpaceId":"AM1:02:032575","patchPanel":"PP:0105:1260379","patchPanelPortA":"16","patchPanelPortB":"17","connectorType":"LC"},"order":{"purchaseOrder":{"number":"156576","amount":"10","startDate":"2018-06-11T22:25:52.206Z","endDate":"2018-07-11T22:25:52.206Z","type":"NEW"},"signature":{"signatory":"DELEGATE","delegate":{"firstName":"John","lastName":"Doe","email":"john.doe@company.com"}}},"notifications":[{"registeredUsers":["jaguarsuser-port-order"],"type":"NOTIFICATION"}]}]} # BulkPhysicalPort | 

    try:
        # Add to Lag
        api_response = api_instance.add_to_lag(port_id, bulk_physical_port)
        print("The response of PortsApi->add_to_lag:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->add_to_lag: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_id** | **UUID**| Port UUID | 
 **bulk_physical_port** | [**BulkPhysicalPort**](BulkPhysicalPort.md)|  | 

### Return type

[**AllPhysicalPortsResponse**](AllPhysicalPortsResponse.md)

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
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_port**
> Port create_port(port_request, dry_run=dry_run)

Create Port

Creates Equinix Fabric™ Port

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.port import Port
from equinix.services.fabricv4.models.port_request import PortRequest
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_request = {"type":"XF_PORT","physicalPortsSpeed":1000,"physicalPortsType":"1000BASE_LX","connectivitySourceType":"COLO","location":{"metroCode":"GV"},"demarcationPointIbx":"GV1","package":{"code":"STANDARD"},"lagEnabled":false,"encapsulation":{"type":"DOT1Q","tagProtocolId":"0x8100"},"project":{"projectId":"8f23b36f-db8f-44c8-a6e5-606e1b485931'"},"account":{"accountNumber":270848},"notifications":[{"registeredUsers":["jaguarsuser-port-order"],"type":"TECHNICAL"}],"order":{"purchaseOrder":{"number":"156576","amount":"10","startDate":"2018-06-11T22:25:52.206Z","endDate":"2018-07-11T22:25:52.206Z","type":"NEW"},"signature":{"signatory":"DELEGATE","delegate":{"firstName":"John","lastName":"Doe","email":"john.doe@company.com"}}},"physicalPorts":[{"demarcationPoint":{"ibx":"GV1","cabinetUniqueSpaceId":"Demarc","cageUniqueSpaceId":"GV1:01:002174","patchPanel":"CP:Demarc:1259684","connectorType":"SC"}}]} # PortRequest | 
    dry_run = False # bool | option to verify that API calls will succeed (optional) (default to False)

    try:
        # Create Port
        api_response = api_instance.create_port(port_request, dry_run=dry_run)
        print("The response of PortsApi->create_port:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->create_port: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_request** | [**PortRequest**](PortRequest.md)|  | 
 **dry_run** | **bool**| option to verify that API calls will succeed | [optional] [default to False]

### Return type

[**Port**](Port.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_port**
> Port delete_port(port_id, dry_run=dry_run)

Delete Port

The API provides capability to delete a single port

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.port import Port
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Port UUID
    dry_run = False # bool | option to verify that API calls will succeed (optional) (default to False)

    try:
        # Delete Port
        api_response = api_instance.delete_port(port_id, dry_run=dry_run)
        print("The response of PortsApi->delete_port:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->delete_port: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_id** | **UUID**| Port UUID | 
 **dry_run** | **bool**| option to verify that API calls will succeed | [optional] [default to False]

### Return type

[**Port**](Port.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**202** | Accepted |  -  |
**400** | Bad request |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_port_by_uuid**
> Port get_port_by_uuid(port_id)

Get Port by ID

Get Port by ID returns details of assigned and available Equinix Fabric port for the specified user credentials. The metro code attribute in the response shows the origin of the proposed connection

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.port import Port
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Port UUID

    try:
        # Get Port by ID
        api_response = api_instance.get_port_by_uuid(port_id)
        print("The response of PortsApi->get_port_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->get_port_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_id** | **UUID**| Port UUID | 

### Return type

[**Port**](Port.md)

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
**403** | Forbidden |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_ports**
> AllPortsResponse get_ports(name=name)

Get All Ports

Get All Ports returns details of all assigned and available ports for the specified user credentials. The metro attribute in the response shows the origin of the proposed connection

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.all_ports_response import AllPortsResponse
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    name = 'name_example' # str | port name to be provided if specific port(s) to be retrieved (optional)

    try:
        # Get All Ports
        api_response = api_instance.get_ports(name=name)
        print("The response of PortsApi->get_ports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->get_ports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **str**| port name to be provided if specific port(s) to be retrieved | [optional] 

### Return type

[**AllPortsResponse**](AllPortsResponse.md)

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
**403** | Forbidden |  -  |
**500** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_vlans**
> LinkProtocolGetResponse get_vlans(port_uuid, offset=offset, limit=limit)

Get Vlans

The API provides capability to retrieve Vlans for a Port

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.link_protocol_get_response import LinkProtocolGetResponse
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_uuid = UUID('557400f8-d360-11e9-bb65-2a2ae2dbcce4') # UUID | Port UUID
    offset = 1 # int | offset (optional)
    limit = 10 # int | number of records to fetch (optional)

    try:
        # Get Vlans
        api_response = api_instance.get_vlans(port_uuid, offset=offset, limit=limit)
        print("The response of PortsApi->get_vlans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->get_vlans: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_uuid** | **UUID**| Port UUID | 
 **offset** | **int**| offset | [optional] 
 **limit** | **int**| number of records to fetch | [optional] 

### Return type

[**LinkProtocolGetResponse**](LinkProtocolGetResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Get Vlans |  -  |
**400** | Bad request |  -  |
**403** | Forbidden |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_ports**
> AllPortsResponse search_ports(port_v4_search_request)

Search Ports

The API provides capability to get list of user's virtual ports using search criteria, including optional filtering, pagination and sorting

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.all_ports_response import AllPortsResponse
from equinix.services.fabricv4.models.port_v4_search_request import PortV4SearchRequest
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_v4_search_request = {"filter":{"or":[{"and":[{"property":"/state","operator":"=","values":["ACTIVE","REPROVISIONING"]},{"property":"/settings/productCode","operator":"=","values":["CX"]},{"property":"/project/projectId","operator":"=","values":["66a2d2f7-b79b-49bc-8642-d2b3c1c138b4"]}]}]},"pagination":{"limit":1000,"offset":0},"sort":[{"property":"/device/name","direction":"DESC"}]} # PortV4SearchRequest | 

    try:
        # Search Ports
        api_response = api_instance.search_ports(port_v4_search_request)
        print("The response of PortsApi->search_ports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->search_ports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_v4_search_request** | [**PortV4SearchRequest**](PortV4SearchRequest.md)|  | 

### Return type

[**AllPortsResponse**](AllPortsResponse.md)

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
**500** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_port_by_uuid**
> AllPortsResponse update_port_by_uuid(port_id, port_change_operation, dry_run=dry_run)

Update Port by ID

Update Port by UUID

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.fabricv4
from equinix.services.fabricv4.models.all_ports_response import AllPortsResponse
from equinix.services.fabricv4.models.port_change_operation import PortChangeOperation
from equinix.services.fabricv4.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.fabricv4.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.fabricv4.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.fabricv4.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.fabricv4.PortsApi(api_client)
    port_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Port UUID
    port_change_operation = [{"op":"replace","path":"/name","value":"1234-ibx-port"}] # List[PortChangeOperation] | 
    dry_run = False # bool | option to verify that API calls will succeed (optional) (default to False)

    try:
        # Update Port by ID
        api_response = api_instance.update_port_by_uuid(port_id, port_change_operation, dry_run=dry_run)
        print("The response of PortsApi->update_port_by_uuid:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PortsApi->update_port_by_uuid: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **port_id** | **UUID**| Port UUID | 
 **port_change_operation** | [**List[PortChangeOperation]**](PortChangeOperation.md)|  | 
 **dry_run** | **bool**| option to verify that API calls will succeed | [optional] [default to False]

### Return type

[**AllPortsResponse**](AllPortsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**202** | Successful operation |  -  |
**400** | Bad request |  -  |
**403** | Forbidden |  -  |
**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

