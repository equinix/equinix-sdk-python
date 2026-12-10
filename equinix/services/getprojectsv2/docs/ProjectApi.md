# equinix.services.getprojectsv2.ProjectApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_all_projects**](ProjectApi.md#get_all_projects) | **GET** /resourceManager/v2/projects | To retrieve projects of a root organization


# **get_all_projects**
> ProjectV2PaginatedResponse get_all_projects(include_permissions=include_permissions, include_inbox=include_inbox, limit=limit, offset=offset)

To retrieve projects of a root organization

To get projects associated to a root organization based on the user permissions

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.getprojectsv2
from equinix.services.getprojectsv2.models.project_v2_paginated_response import ProjectV2PaginatedResponse
from equinix.services.getprojectsv2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.getprojectsv2.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.getprojectsv2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.getprojectsv2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.getprojectsv2.ProjectApi(api_client)
    include_permissions = False # bool | whether to include the user permissions on the project resource (optional) (default to False)
    include_inbox = False # bool | Whether to include the projects with inbox classification or not (optional) (default to False)
    limit = 20 # int | Limits the number of returned results (optional) (default to 20)
    offset = 0 # int | Offset from which start returned results (optional) (default to 0)

    try:
        # To retrieve projects of a root organization
        api_response = api_instance.get_all_projects(include_permissions=include_permissions, include_inbox=include_inbox, limit=limit, offset=offset)
        print("The response of ProjectApi->get_all_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ProjectApi->get_all_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **include_permissions** | **bool**| whether to include the user permissions on the project resource | [optional] [default to False]
 **include_inbox** | **bool**| Whether to include the projects with inbox classification or not | [optional] [default to False]
 **limit** | **int**| Limits the number of returned results | [optional] [default to 20]
 **offset** | **int**| Offset from which start returned results | [optional] [default to 0]

### Return type

[**ProjectV2PaginatedResponse**](ProjectV2PaginatedResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of projects |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

