# equinix.services.workvisitsv2.WorkVisitApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**schedule_work_visit_services**](WorkVisitApi.md#schedule_work_visit_services) | **POST** /colocations/v2/orders/workVisits | Schedule Work Visit Services
[**update_a_work_visit_order**](WorkVisitApi.md#update_a_work_visit_order) | **PATCH** /colocations/v2/orders/workVisits/{orderId} | Update a work visit order


# **schedule_work_visit_services**
> schedule_work_visit_services(workvisit_create=workvisit_create)

Schedule Work Visit Services

This method creates a work visit request that grants IBX visitors access for up to two weeks. This can only be done by a user with work visit request permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.workvisitsv2
from equinix.services.workvisitsv2.models.workvisit_create import WorkvisitCreate
from equinix.services.workvisitsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.workvisitsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.workvisitsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.workvisitsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.workvisitsv2.WorkVisitApi(api_client)
    workvisit_create = equinix.services.workvisitsv2.WorkvisitCreate() # WorkvisitCreate |  (optional)

    try:
        # Schedule Work Visit Services
        api_instance.schedule_work_visit_services(workvisit_create=workvisit_create)
    except Exception as e:
        print("Exception when calling WorkVisitApi->schedule_work_visit_services: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workvisit_create** | [**WorkvisitCreate**](WorkvisitCreate.md)|  | [optional] 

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
**201** | Created |  * Location - Location of Work Visit request \&quot;/orders/1-23232322\&quot; <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_a_work_visit_order**
> update_a_work_visit_order(order_id, modify_request)

Update a work visit order

This method modifies work visit details, such as contacts and visiting information, for a user with work visit request permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.workvisitsv2
from equinix.services.workvisitsv2.models.modify_request import ModifyRequest
from equinix.services.workvisitsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.workvisitsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.workvisitsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.workvisitsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.workvisitsv2.WorkVisitApi(api_client)
    order_id = 'order_id_example' # str | Identifier of the work visit orders
    modify_request = equinix.services.workvisitsv2.ModifyRequest() # ModifyRequest | The work visit order to be updated

    try:
        # Update a work visit order
        api_instance.update_a_work_visit_order(order_id, modify_request)
    except Exception as e:
        print("Exception when calling WorkVisitApi->update_a_work_visit_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Identifier of the work visit orders | 
 **modify_request** | [**ModifyRequest**](ModifyRequest.md)| The work visit order to be updated | 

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
**202** | Accepted |  * Location - Location of Work Visit request <br>  |
**204** | No content |  * Location - Location of Work Visit request <br>  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

