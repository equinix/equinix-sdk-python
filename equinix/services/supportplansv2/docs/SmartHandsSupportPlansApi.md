# equinix.services.supportplansv2.SmartHandsSupportPlansApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**retrieve_smart_hands_support_plans**](SmartHandsSupportPlansApi.md#retrieve_smart_hands_support_plans) | **GET** /colocations/v2/supportPlans | Retrieve Smart Hands support plans


# **retrieve_smart_hands_support_plans**
> SupportPlanResponse retrieve_smart_hands_support_plans(account_numbers=account_numbers, ibxs=ibxs, offset=offset, limit=limit, sorts=sorts, plan_ids=plan_ids)

Retrieve Smart Hands support plans

This method retrieves all the available Smart Hands support plans and its remaining minutes to consume for a user with Smart Hands support plans viewing permission.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.supportplansv2
from equinix.services.supportplansv2.models.retrieve_smart_hands_support_plans_sorts_parameter_inner import RetrieveSmartHandsSupportPlansSortsParameterInner
from equinix.services.supportplansv2.models.support_plan_response import SupportPlanResponse
from equinix.services.supportplansv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.supportplansv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.supportplansv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.supportplansv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.supportplansv2.SmartHandsSupportPlansApi(api_client)
    account_numbers = ['account_numbers_example'] # List[str] | List of accounts to be filtered (optional)
    ibxs = ['ibxs_example'] # List[str] | List of IBXs to be filtered (optional)
    offset = 0 # int | Use `offset` to control the number of records to be skipped in the response. (optional) (default to 0)
    limit = 10 # int | Use `limit` to restrict the number of records in the response. (optional) (default to 10)
    sorts = [equinix.services.supportplansv2.RetrieveSmartHandsSupportPlansSortsParameterInner()] # List[RetrieveSmartHandsSupportPlansSortsParameterInner] | Sort the users in the response in a particular order. For descending order, prefix the field name with '-'. (optional)
    plan_ids = ['plan_ids_example'] # List[str] | List of PlanIds to be filtered (optional)

    try:
        # Retrieve Smart Hands support plans
        api_response = api_instance.retrieve_smart_hands_support_plans(account_numbers=account_numbers, ibxs=ibxs, offset=offset, limit=limit, sorts=sorts, plan_ids=plan_ids)
        print("The response of SmartHandsSupportPlansApi->retrieve_smart_hands_support_plans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SmartHandsSupportPlansApi->retrieve_smart_hands_support_plans: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_numbers** | [**List[str]**](str.md)| List of accounts to be filtered | [optional] 
 **ibxs** | [**List[str]**](str.md)| List of IBXs to be filtered | [optional] 
 **offset** | **int**| Use &#x60;offset&#x60; to control the number of records to be skipped in the response. | [optional] [default to 0]
 **limit** | **int**| Use &#x60;limit&#x60; to restrict the number of records in the response. | [optional] [default to 10]
 **sorts** | [**List[RetrieveSmartHandsSupportPlansSortsParameterInner]**](RetrieveSmartHandsSupportPlansSortsParameterInner.md)| Sort the users in the response in a particular order. For descending order, prefix the field name with &#39;-&#39;. | [optional] 
 **plan_ids** | [**List[str]**](str.md)| List of PlanIds to be filtered | [optional] 

### Return type

[**SupportPlanResponse**](SupportPlanResponse.md)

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
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

