# equinix.services.crossconnectsv2.CrossConnectsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**order_cross_connects**](CrossConnectsApi.md#order_cross_connects) | **POST** /colocations/v2/orders/crossConnects | Order cross connects
[**place_cross_connect_deinstallation_order**](CrossConnectsApi.md#place_cross_connect_deinstallation_order) | **POST** /colocations/v2/orders/crossConnects/deinstall | Place cross connect deinstallation order
[**update_a_cross_connect_order**](CrossConnectsApi.md#update_a_cross_connect_order) | **PATCH** /colocations/v2/orders/crossConnects/{orderId} | Update a cross connects order


# **order_cross_connects**
> order_cross_connects(layer1_create=layer1_create)

Order cross connects

This method creates an order for single or multiple standard cross connects at locations where a user has cross connects ordering permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.crossconnectsv2
from equinix.services.crossconnectsv2.models.layer1_create import Layer1Create
from equinix.services.crossconnectsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.crossconnectsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.crossconnectsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.crossconnectsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.crossconnectsv2.CrossConnectsApi(api_client)
    layer1_create = {"customerReferenceId":"Customer Reference information free text","description":"Please provide any additonal details the technician may need to complete your request.","details":[{"aSide":{"connectionService":"COAX","mediaType":"COAX","protocolType":"E3","connectorType":"BNC","patchPanel":{"id":"CP:0104:0123129","portA":10,"portB":11}},"zSide":{"providerName":"New Customer Name for connections","ibx":"AM1","connectionService":"COAX","loaAttachmentId":"85d9660a-f877-405a-b38e-8e61a4f77f44"}}],"purchaseOrder":{"type":"NEW","amount":10000,"startDate":"2020-03-04","endDate":"2021-03-04","attachmentId":"85d9660a-f877-405a-b38e-8e61a4f77f44"},"attachments":[{"id":"85d9660a-f877-405a-b38e-8e61a4f77f44","name":"additionalattachment.docx"}],"contacts":[{"type":"TECHNICAL","firstName":"John'","lastName":"Doe","availability":"WORK_HOURS","timezone":"America/New_York","details":[{"value":"johndoe@acme.com","type":"EMAIL"},{"value":"+65-1111111","type":"PHONE"},{"value":"+65-1111111","type":"MOBILE"}]},{"registeredUsers":["johndoe@acme.com"],"type":"NOTIFICATION"}]} # Layer1Create |  (optional)

    try:
        # Order cross connects
        api_instance.order_cross_connects(layer1_create=layer1_create)
    except Exception as e:
        print("Exception when calling CrossConnectsApi->order_cross_connects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **layer1_create** | [**Layer1Create**](Layer1Create.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Layer 1 Created |  * Location - Location on newly created deinstall request <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **place_cross_connect_deinstallation_order**
> place_cross_connect_deinstallation_order(layer1_deinstall_request=layer1_deinstall_request)

Place cross connect deinstallation order

This API allows user to initiate a cross connect deinstallation request. Cross connect asset will be removed according to order placed.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.crossconnectsv2
from equinix.services.crossconnectsv2.models.layer1_deinstall_request import Layer1DeinstallRequest
from equinix.services.crossconnectsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.crossconnectsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.crossconnectsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.crossconnectsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.crossconnectsv2.CrossConnectsApi(api_client)
    layer1_deinstall_request = {"customerReferenceId":"Customer Reference information free text","description":"Please proceed with deinstallation.","details":[{"assetId":"4-1234567890","proceedWithLiveTraffic":false,"patchEquipment":{"cabinetId":"CH3:01:123456:0000","details":"patch cable for this port","port":12}}],"removalDate":"2022-11-23","purchaseOrder":{"type":"NEW","number":"1111111111","amount":10000,"startDate":"2020-03-04","endDate":"2021-03-04","attachmentId":"85d9660a-f877-405a-b38e-8e61a4f77f44"},"attachments":[{"id":"85d9660a-f877-405a-b38e-8e61a4f77f44","name":"additionalattachment.docx"}],"contacts":[{"type":"TECHNICAL","firstName":"john","lastName":"doe","availability":"ANYTIME","timezone":"Atlantic/Canary","details":[{"value":"+1234567890","type":"PHONE"},{"value":"+1234567890","type":"MOBILE"}]},{"registeredUsers":["johndoe@acme.com","janedoe@acme.com"],"type":"NOTIFICATION","availability":"ANYTIME","timezone":"Atlantic/Canary"}]} # Layer1DeinstallRequest |  (optional)

    try:
        # Place cross connect deinstallation order
        api_instance.place_cross_connect_deinstallation_order(layer1_deinstall_request=layer1_deinstall_request)
    except Exception as e:
        print("Exception when calling CrossConnectsApi->place_cross_connect_deinstallation_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **layer1_deinstall_request** | [**Layer1DeinstallRequest**](Layer1DeinstallRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Layer 1 deinstall requested |  * Location - Location on newly created deinstall request <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_cross_connect_order**
> update_a_cross_connect_order(order_id, modify_request)

Update a cross connects order

This method updates a cross connects order by its ID for a user with permission to view this request.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.crossconnectsv2
from equinix.services.crossconnectsv2.models.modify_request import ModifyRequest
from equinix.services.crossconnectsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.crossconnectsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.crossconnectsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.crossconnectsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.crossconnectsv2.CrossConnectsApi(api_client)
    order_id = 'order_id_example' # str | Identifier of the cross connect order
    modify_request = equinix.services.crossconnectsv2.ModifyRequest() # ModifyRequest | The cross connect to be updated

    try:
        # Update a cross connects order
        api_instance.update_a_cross_connect_order(order_id, modify_request)
    except Exception as e:
        print("Exception when calling CrossConnectsApi->update_a_cross_connect_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the cross connect order | 
 **modify_request** | [**ModifyRequest**](ModifyRequest.md)| The cross connect to be updated | 

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  * Location - Location on newly created deinstall request <br>  |
**204** | No content |  * Location - Location on newly created deinstall request <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

