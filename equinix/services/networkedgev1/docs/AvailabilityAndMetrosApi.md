# equinix.services.networkedgev1.AvailabilityAndMetrosApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_agreement**](AvailabilityAndMetrosApi.md#create_agreement) | **POST** /ne/v1/agreements/accounts | Create an agreement
[**get_accounts_with_status**](AvailabilityAndMetrosApi.md#get_accounts_with_status) | **GET** /ne/v1/accounts/{metro} | List Accounts by Metro
[**get_agreement_status**](AvailabilityAndMetrosApi.md#get_agreement_status) | **GET** /ne/v1/agreements/accounts | Get Agreement Status
[**get_allowed_interfaces**](AvailabilityAndMetrosApi.md#get_allowed_interfaces) | **GET** /ne/v1/deviceTypes/{deviceType}/interfaces | List Allowed Interfaces
[**get_metros**](AvailabilityAndMetrosApi.md#get_metros) | **GET** /ne/v1/metros | List Available Metros
[**get_notifications**](AvailabilityAndMetrosApi.md#get_notifications) | **GET** /ne/v1/notifications | Get Downtime Notifications
[**get_order_summary**](AvailabilityAndMetrosApi.md#get_order_summary) | **GET** /ne/v1/orderSummaries | Get Order Summary
[**get_order_terms**](AvailabilityAndMetrosApi.md#get_order_terms) | **GET** /ne/v1/agreements/orders | Get Order Terms
[**get_public_keys**](AvailabilityAndMetrosApi.md#get_public_keys) | **GET** /ne/v1/publicKeys | Get Public Keys
[**get_vendor_terms**](AvailabilityAndMetrosApi.md#get_vendor_terms) | **GET** /ne/v1/agreements/vendors | Get Vendor Terms
[**get_virtual_device_types**](AvailabilityAndMetrosApi.md#get_virtual_device_types) | **GET** /ne/v1/deviceTypes | List Device Types
[**post_public_key**](AvailabilityAndMetrosApi.md#post_public_key) | **POST** /ne/v1/publicKeys | Create Public Key
[**retrieve_price**](AvailabilityAndMetrosApi.md#retrieve_price) | **GET** /ne/v1/prices | Calculate Price
[**update_license_token**](AvailabilityAndMetrosApi.md#update_license_token) | **PUT** /ne/v1/devices/{uuid}/licenseTokens | Update License Token/ID/Code
[**upload_file**](AvailabilityAndMetrosApi.md#upload_file) | **POST** /ne/v1/files | Upload File
[**upload_license**](AvailabilityAndMetrosApi.md#upload_license) | **POST** /ne/v1/devices/licenseFiles | Upload License File
[**upload_license_for_device**](AvailabilityAndMetrosApi.md#upload_license_for_device) | **POST** /ne/v1/devices/licenseFiles/{uuid} | Upload License for a Virtual Device


# **create_agreement**
> AgreementAcceptResponse create_agreement(agreement_accept_request)

Create an agreement

Call this API to post an agreement. The authorization token and content-type are the only headers that are passed to this API and a response is received based on the values passed.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.agreement_accept_request import AgreementAcceptRequest
from equinix.services.networkedgev1.models.agreement_accept_response import AgreementAcceptResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    agreement_accept_request = equinix.services.networkedgev1.AgreementAcceptRequest() # AgreementAcceptRequest | agreementAcceptRequest

    try:
        # Create an agreement
        api_response = api_instance.create_agreement(agreement_accept_request)
        print("The response of AvailabilityAndMetrosApi->create_agreement:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->create_agreement: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agreement_accept_request** | [**AgreementAcceptRequest**](AgreementAcceptRequest.md)| agreementAcceptRequest | 

### Return type

[**AgreementAcceptResponse**](AgreementAcceptResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The request is fulfilled. |  -  |
**400** | Bad Request |  -  |
**404** | Resource not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_accounts_with_status**
> PageResponseMetroAccountResponse get_accounts_with_status(metro, account_ucm_id=account_ucm_id)

List Accounts by Metro

Gets accounts by metro. You must have an account in a metro to create a virtual device there. To create an account go to "accountCreateUrl".

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.page_response_metro_account_response import PageResponseMetroAccountResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    metro = 'SV' # str | Metro region for which you want to check your account status
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | Unique ID of an account (optional)

    try:
        # List Accounts by Metro
        api_response = api_instance.get_accounts_with_status(metro, account_ucm_id=account_ucm_id)
        print("The response of AvailabilityAndMetrosApi->get_accounts_with_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_accounts_with_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **metro** | **str**| Metro region for which you want to check your account status | 
 **account_ucm_id** | **str**| Unique ID of an account | [optional] 

### Return type

[**PageResponseMetroAccountResponse**](PageResponseMetroAccountResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successfully retrieved the account details |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_agreement_status**
> AgreementStatusResponse get_agreement_status(account_number=account_number)

Get Agreement Status

Call this API to find out the status of your agreement, whether it is valid or not, or to just read the agreement terms.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.agreement_status_response import AgreementStatusResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    account_number = '123456' # str | Unique identifier of the customer account. (optional)

    try:
        # Get Agreement Status
        api_response = api_instance.get_agreement_status(account_number=account_number)
        print("The response of AvailabilityAndMetrosApi->get_agreement_status:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_agreement_status: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **str**| Unique identifier of the customer account. | [optional] 

### Return type

[**AgreementStatusResponse**](AgreementStatusResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successfully retrieved Status |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_allowed_interfaces**
> AllowedInterfaceResponse get_allowed_interfaces(device_type, device_management_type, mode=mode, cluster=cluster, sdwan=sdwan, connectivity=connectivity, core=core, memory=memory, unit=unit, flavor=flavor, version=version, software_pkg=software_pkg)

List Allowed Interfaces

Returns the interface details for a device type with a chosen configuration. You must pass the device type as the path parameter.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.allowed_interface_response import AllowedInterfaceResponse
from equinix.services.networkedgev1.models.device_type_code import DeviceTypeCode
from equinix.services.networkedgev1.models.get_allowed_interfaces_connectivity_parameter import GetAllowedInterfacesConnectivityParameter
from equinix.services.networkedgev1.models.get_allowed_interfaces_device_management_type_parameter import GetAllowedInterfacesDeviceManagementTypeParameter
from equinix.services.networkedgev1.models.get_allowed_interfaces_mode_parameter import GetAllowedInterfacesModeParameter
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    device_type = equinix.services.networkedgev1.DeviceTypeCode() # DeviceTypeCode | Device type code. PA-VM.
    device_management_type = equinix.services.networkedgev1.GetAllowedInterfacesDeviceManagementTypeParameter() # GetAllowedInterfacesDeviceManagementTypeParameter | Device management type. SELF-CONFIGURED
    mode = equinix.services.networkedgev1.GetAllowedInterfacesModeParameter() # GetAllowedInterfacesModeParameter | License mode, either Subscription or BYOL. (optional)
    cluster = false # bool | Whether you want a cluster device. (optional)
    sdwan = false # bool | Whether you want an SD-WAN device. (optional)
    connectivity = equinix.services.networkedgev1.GetAllowedInterfacesConnectivityParameter() # GetAllowedInterfacesConnectivityParameter | Type of connectivity you want. INTERNET-ACCESS, PRIVATE, or INTERNET-ACCESS-WITH-PRVT-MGMT. PRIVATE devices do not have ACLs or bandwidth. (optional)
    core = 4 # int | The desired number of cores. (optional)
    memory = 4 # int | Desired memory. (optional)
    unit = 'GB' # str | Unit of memory. GB or MB. (optional)
    flavor = 'small' # str | Flavor of device. (optional)
    version = '17.06.01' # str | Version. (optional)
    software_pkg = 'SEC' # str | Software package. (optional)

    try:
        # List Allowed Interfaces
        api_response = api_instance.get_allowed_interfaces(device_type, device_management_type, mode=mode, cluster=cluster, sdwan=sdwan, connectivity=connectivity, core=core, memory=memory, unit=unit, flavor=flavor, version=version, software_pkg=software_pkg)
        print("The response of AvailabilityAndMetrosApi->get_allowed_interfaces:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_allowed_interfaces: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device_type** | [**DeviceTypeCode**](.md)| Device type code. PA-VM. | 
 **device_management_type** | [**GetAllowedInterfacesDeviceManagementTypeParameter**](.md)| Device management type. SELF-CONFIGURED | 
 **mode** | [**GetAllowedInterfacesModeParameter**](.md)| License mode, either Subscription or BYOL. | [optional] 
 **cluster** | **bool**| Whether you want a cluster device. | [optional] 
 **sdwan** | **bool**| Whether you want an SD-WAN device. | [optional] 
 **connectivity** | [**GetAllowedInterfacesConnectivityParameter**](.md)| Type of connectivity you want. INTERNET-ACCESS, PRIVATE, or INTERNET-ACCESS-WITH-PRVT-MGMT. PRIVATE devices do not have ACLs or bandwidth. | [optional] 
 **core** | **int**| The desired number of cores. | [optional] 
 **memory** | **int**| Desired memory. | [optional] 
 **unit** | **str**| Unit of memory. GB or MB. | [optional] 
 **flavor** | **str**| Flavor of device. | [optional] 
 **version** | **str**| Version. | [optional] 
 **software_pkg** | **str**| Software package. | [optional] 

### Return type

[**AllowedInterfaceResponse**](AllowedInterfaceResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_metros**
> GetMetrosResponse get_metros(region=region, offset=offset, limit=limit)

List Available Metros

Gets the available list of metros where NE platform is available. Please note that an account must be created for each country where virtual devices are being purchased.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_metros_response import GetMetrosResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    region = 'AMER' # str | Name of the region for which you want metros (e.g., AMER) (optional)
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)

    try:
        # List Available Metros
        api_response = api_instance.get_metros(region=region, offset=offset, limit=limit)
        print("The response of AvailabilityAndMetrosApi->get_metros:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_metros: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **region** | **str**| Name of the region for which you want metros (e.g., AMER) | [optional] 
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]

### Return type

[**GetMetrosResponse**](GetMetrosResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_notifications**
> DowntimeNotification get_notifications()

Get Downtime Notifications

Returns all planned and unplanned downtime notifications related to APIs and infrastructure. Please pass a token in the header.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.downtime_notification import DowntimeNotification
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)

    try:
        # Get Downtime Notifications
        api_response = api_instance.get_notifications()
        print("The response of AvailabilityAndMetrosApi->get_notifications:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_notifications: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**DowntimeNotification**](DowntimeNotification.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_order_summary**
> PageResponse get_order_summary(account_number=account_number, metro=metro, vendor_package=vendor_package, license_type=license_type, software_package=software_package, throughput=throughput, throughput_unit=throughput_unit, term_length=term_length, additional_bandwidth=additional_bandwidth, virtual_device_uuid=virtual_device_uuid, device_management_type=device_management_type, core=core, secondary_account_number=secondary_account_number, secondary_metro=secondary_metro, secondary_additional_bandwidth=secondary_additional_bandwidth, account_ucm_id=account_ucm_id, ordering_contact=ordering_contact)

Get Order Summary

Gets the order summary as a printable pdf file. This API helps customers who have to go through a PO process at their end to make a purchase and need a formal quote

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_allowed_interfaces_device_management_type_parameter import GetAllowedInterfacesDeviceManagementTypeParameter
from equinix.services.networkedgev1.models.get_allowed_interfaces_mode_parameter import GetAllowedInterfacesModeParameter
from equinix.services.networkedgev1.models.get_vendor_terms_vendor_package_parameter import GetVendorTermsVendorPackageParameter
from equinix.services.networkedgev1.models.page_response import PageResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    account_number = 123456 # int | Account number (optional)
    metro = 'SV' # str | Metro (optional)
    vendor_package = equinix.services.networkedgev1.GetVendorTermsVendorPackageParameter() # GetVendorTermsVendorPackageParameter | Vendor package (optional)
    license_type = equinix.services.networkedgev1.GetAllowedInterfacesModeParameter() # GetAllowedInterfacesModeParameter | License type (optional)
    software_package = 'AX' # str | Software package (optional)
    throughput = 100 # int | Throughput (optional)
    throughput_unit = 'Mbps' # str | Throughput unit (optional)
    term_length = '12' # str | Term length (in months) (optional)
    additional_bandwidth = 100 # int | Additional bandwidth (in Mbps) (optional)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Virtual device unique Id (only required if existing device is being modified) (optional)
    device_management_type = equinix.services.networkedgev1.GetAllowedInterfacesDeviceManagementTypeParameter() # GetAllowedInterfacesDeviceManagementTypeParameter | The device management type (optional)
    core = 4 # int | The number of cores (optional)
    secondary_account_number = 123457 # int | Secondary account number (in case you have a device pair) (optional)
    secondary_metro = 'SV' # str | Secondary metro (in case you have a device pair) (optional)
    secondary_additional_bandwidth = 100 # int | Secondary additional bandwidth (in Mbps) (optional)
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | Account unique ID (optional)
    ordering_contact = 'cust0001' # str | Reseller customer username (optional)

    try:
        # Get Order Summary
        api_response = api_instance.get_order_summary(account_number=account_number, metro=metro, vendor_package=vendor_package, license_type=license_type, software_package=software_package, throughput=throughput, throughput_unit=throughput_unit, term_length=term_length, additional_bandwidth=additional_bandwidth, virtual_device_uuid=virtual_device_uuid, device_management_type=device_management_type, core=core, secondary_account_number=secondary_account_number, secondary_metro=secondary_metro, secondary_additional_bandwidth=secondary_additional_bandwidth, account_ucm_id=account_ucm_id, ordering_contact=ordering_contact)
        print("The response of AvailabilityAndMetrosApi->get_order_summary:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_order_summary: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **int**| Account number | [optional] 
 **metro** | **str**| Metro | [optional] 
 **vendor_package** | [**GetVendorTermsVendorPackageParameter**](.md)| Vendor package | [optional] 
 **license_type** | [**GetAllowedInterfacesModeParameter**](.md)| License type | [optional] 
 **software_package** | **str**| Software package | [optional] 
 **throughput** | **int**| Throughput | [optional] 
 **throughput_unit** | **str**| Throughput unit | [optional] 
 **term_length** | **str**| Term length (in months) | [optional] 
 **additional_bandwidth** | **int**| Additional bandwidth (in Mbps) | [optional] 
 **virtual_device_uuid** | **str**| Virtual device unique Id (only required if existing device is being modified) | [optional] 
 **device_management_type** | [**GetAllowedInterfacesDeviceManagementTypeParameter**](.md)| The device management type | [optional] 
 **core** | **int**| The number of cores | [optional] 
 **secondary_account_number** | **int**| Secondary account number (in case you have a device pair) | [optional] 
 **secondary_metro** | **str**| Secondary metro (in case you have a device pair) | [optional] 
 **secondary_additional_bandwidth** | **int**| Secondary additional bandwidth (in Mbps) | [optional] 
 **account_ucm_id** | **str**| Account unique ID | [optional] 
 **ordering_contact** | **str**| Reseller customer username | [optional] 

### Return type

[**PageResponse**](PageResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | ContentType- application/pdf, charset UTF-8. The response is a pdf file that you can save or view online. |  -  |
**400** | Bad Request |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_order_terms**
> OrderTermsResponse get_order_terms()

Get Order Terms

Retrieves the terms and conditions of orders. Please read the terms and conditions before placing an order.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.order_terms_response import OrderTermsResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)

    try:
        # Get Order Terms
        api_response = api_instance.get_order_terms()
        print("The response of AvailabilityAndMetrosApi->get_order_terms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_order_terms: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**OrderTermsResponse**](OrderTermsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successfully retrieved Status |  -  |
**400** | Bad Request |  -  |
**404** | Resource not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_public_keys**
> GetPublicKeysResponse get_public_keys(account_ucm_id=account_ucm_id, project_ids=project_ids)

Get Public Keys

Returns the SSH public keys associated with this organization. If you are a reseller, please pass the account number of you customer to get the public keys.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_public_keys_response import GetPublicKeysResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | This field is for resellers. Please pass the accountUcmId of your customer to get the public keys. (optional)
    project_ids = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8,3da0a663-20d9-4b8f-8c5d-d5cf706840c9' # str | If projectIds are different from default projectIds, must pass a projectIds parameter (optional)

    try:
        # Get Public Keys
        api_response = api_instance.get_public_keys(account_ucm_id=account_ucm_id, project_ids=project_ids)
        print("The response of AvailabilityAndMetrosApi->get_public_keys:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_public_keys: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_ucm_id** | **str**| This field is for resellers. Please pass the accountUcmId of your customer to get the public keys. | [optional] 
 **project_ids** | **str**| If projectIds are different from default projectIds, must pass a projectIds parameter | [optional] 

### Return type

[**GetPublicKeysResponse**](GetPublicKeysResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Success |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_vendor_terms**
> VendorTermsResponse get_vendor_terms(vendor_package=vendor_package, license_type=license_type)

Get Vendor Terms

Returns a link to a vendor's terms. The term "vendor" refers to the vendor of a virtual device on the Network Edge platform.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.get_allowed_interfaces_mode_parameter import GetAllowedInterfacesModeParameter
from equinix.services.networkedgev1.models.get_vendor_terms_vendor_package_parameter import GetVendorTermsVendorPackageParameter
from equinix.services.networkedgev1.models.vendor_terms_response import VendorTermsResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    vendor_package = equinix.services.networkedgev1.GetVendorTermsVendorPackageParameter() # GetVendorTermsVendorPackageParameter | The vendor package code. (optional)
    license_type = equinix.services.networkedgev1.GetAllowedInterfacesModeParameter() # GetAllowedInterfacesModeParameter | The type of license (e.g., Subscription, BYOL). (optional)

    try:
        # Get Vendor Terms
        api_response = api_instance.get_vendor_terms(vendor_package=vendor_package, license_type=license_type)
        print("The response of AvailabilityAndMetrosApi->get_vendor_terms:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_vendor_terms: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **vendor_package** | [**GetVendorTermsVendorPackageParameter**](.md)| The vendor package code. | [optional] 
 **license_type** | [**GetAllowedInterfacesModeParameter**](.md)| The type of license (e.g., Subscription, BYOL). | [optional] 

### Return type

[**VendorTermsResponse**](VendorTermsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successfully retrieved the vendor&#39;s terms |  -  |
**400** | Bad Request |  -  |
**404** | Resource not found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_virtual_device_types**
> GetDeviceTypesResponse get_virtual_device_types(device_type_code=device_type_code, category=category, offset=offset, limit=limit, project_id=project_id)

List Device Types

Returns device types (e.g., routers and firewalls) that can be launched on the NE platform.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_type_code import DeviceTypeCode
from equinix.services.networkedgev1.models.get_device_types_response import GetDeviceTypesResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    device_type_code = equinix.services.networkedgev1.DeviceTypeCode() # DeviceTypeCode | Device type code (e.g., C8000V) (optional)
    category = 'ROUTER' # str | Category. One of FIREWALL, ROUTER or SD-WAN (optional)
    offset = 0 # int | Specifies where to start a page. It is the starting point of the collection returned from the server. (optional) (default to 0)
    limit = 20 # int | Specifies the page size. (optional) (default to 20)
    project_id = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectId is different from default projectId, must pass a projectId parameter (optional)

    try:
        # List Device Types
        api_response = api_instance.get_virtual_device_types(device_type_code=device_type_code, category=category, offset=offset, limit=limit, project_id=project_id)
        print("The response of AvailabilityAndMetrosApi->get_virtual_device_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->get_virtual_device_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **device_type_code** | [**DeviceTypeCode**](.md)| Device type code (e.g., C8000V) | [optional] 
 **category** | **str**| Category. One of FIREWALL, ROUTER or SD-WAN | [optional] 
 **offset** | **int**| Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]
 **limit** | **int**| Specifies the page size. | [optional] [default to 20]
 **project_id** | **str**| If projectId is different from default projectId, must pass a projectId parameter | [optional] 

### Return type

[**GetDeviceTypesResponse**](GetDeviceTypesResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **post_public_key**
> PublicKeyResponse post_public_key(public_key_request)

Create Public Key

Creates a public key. If you are a reseller, pass the account number of your customer to create a key-name and key-value pair.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.public_key_request import PublicKeyRequest
from equinix.services.networkedgev1.models.public_key_response import PublicKeyResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    public_key_request = equinix.services.networkedgev1.PublicKeyRequest() # PublicKeyRequest | keyName, keyValue, and keyType

    try:
        # Create Public Key
        api_response = api_instance.post_public_key(public_key_request)
        print("The response of AvailabilityAndMetrosApi->post_public_key:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->post_public_key: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **public_key_request** | [**PublicKeyRequest**](PublicKeyRequest.md)| keyName, keyValue, and keyType | 

### Return type

[**PublicKeyResponse**](PublicKeyResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created. The unique Id of the newly created key is in the location header of the response. |  * Location - URL of the created RMA request. <br>  |
**400** | Bad Request |  -  |
**404** | Resource Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieve_price**
> CompositePriceResponse retrieve_price(account_number=account_number, metro=metro, vendor_package=vendor_package, license_type=license_type, software_package=software_package, throughput=throughput, throughput_unit=throughput_unit, term_length=term_length, additional_bandwidth=additional_bandwidth, virtual_device_uuid=virtual_device_uuid, device_management_type=device_management_type, core=core, secondary_account_number=secondary_account_number, secondary_metro=secondary_metro, secondary_additional_bandwidth=secondary_additional_bandwidth, account_ucm_id=account_ucm_id, ordering_contact=ordering_contact)

Calculate Price

Returns the price of a virtual device and license based on account number and other fields. Please note that the listed price does not include the price of any optional features added to the device, some of which are charged.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.composite_price_response import CompositePriceResponse
from equinix.services.networkedgev1.models.get_allowed_interfaces_device_management_type_parameter import GetAllowedInterfacesDeviceManagementTypeParameter
from equinix.services.networkedgev1.models.get_allowed_interfaces_mode_parameter import GetAllowedInterfacesModeParameter
from equinix.services.networkedgev1.models.get_vendor_terms_vendor_package_parameter import GetVendorTermsVendorPackageParameter
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    account_number = 123456 # int | Account number (optional)
    metro = 'SV' # str | Metro (optional)
    vendor_package = equinix.services.networkedgev1.GetVendorTermsVendorPackageParameter() # GetVendorTermsVendorPackageParameter | Vendor package (optional)
    license_type = equinix.services.networkedgev1.GetAllowedInterfacesModeParameter() # GetAllowedInterfacesModeParameter | License type (optional)
    software_package = 'AX' # str | Software package (optional)
    throughput = 100 # int | Throughput (optional)
    throughput_unit = 'Mbps' # str | Throughput unit (optional)
    term_length = '12' # str | Term length (in months) (optional)
    additional_bandwidth = 100 # int | Additional bandwidth (in Mbps) (optional)
    virtual_device_uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Virtual device unique Id (only required if existing device is being modified) (optional)
    device_management_type = equinix.services.networkedgev1.GetAllowedInterfacesDeviceManagementTypeParameter() # GetAllowedInterfacesDeviceManagementTypeParameter | The device management type (optional)
    core = 4 # int | The number of cores (optional)
    secondary_account_number = 123457 # int | The secondary account number (for HA) (optional)
    secondary_metro = 'SV' # str | Secondary metro (for HA) (optional)
    secondary_additional_bandwidth = 100 # int | Secondary additional bandwidth (in Mbps for HA) (optional)
    account_ucm_id = '92D27009-EA33-4b60-B4FB-D3C4ED589649' # str | Account unique ID (optional)
    ordering_contact = 'cust0001' # str | Reseller customer username (optional)

    try:
        # Calculate Price
        api_response = api_instance.retrieve_price(account_number=account_number, metro=metro, vendor_package=vendor_package, license_type=license_type, software_package=software_package, throughput=throughput, throughput_unit=throughput_unit, term_length=term_length, additional_bandwidth=additional_bandwidth, virtual_device_uuid=virtual_device_uuid, device_management_type=device_management_type, core=core, secondary_account_number=secondary_account_number, secondary_metro=secondary_metro, secondary_additional_bandwidth=secondary_additional_bandwidth, account_ucm_id=account_ucm_id, ordering_contact=ordering_contact)
        print("The response of AvailabilityAndMetrosApi->retrieve_price:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->retrieve_price: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_number** | **int**| Account number | [optional] 
 **metro** | **str**| Metro | [optional] 
 **vendor_package** | [**GetVendorTermsVendorPackageParameter**](.md)| Vendor package | [optional] 
 **license_type** | [**GetAllowedInterfacesModeParameter**](.md)| License type | [optional] 
 **software_package** | **str**| Software package | [optional] 
 **throughput** | **int**| Throughput | [optional] 
 **throughput_unit** | **str**| Throughput unit | [optional] 
 **term_length** | **str**| Term length (in months) | [optional] 
 **additional_bandwidth** | **int**| Additional bandwidth (in Mbps) | [optional] 
 **virtual_device_uuid** | **str**| Virtual device unique Id (only required if existing device is being modified) | [optional] 
 **device_management_type** | [**GetAllowedInterfacesDeviceManagementTypeParameter**](.md)| The device management type | [optional] 
 **core** | **int**| The number of cores | [optional] 
 **secondary_account_number** | **int**| The secondary account number (for HA) | [optional] 
 **secondary_metro** | **str**| Secondary metro (for HA) | [optional] 
 **secondary_additional_bandwidth** | **int**| Secondary additional bandwidth (in Mbps for HA) | [optional] 
 **account_ucm_id** | **str**| Account unique ID | [optional] 
 **ordering_contact** | **str**| Reseller customer username | [optional] 

### Return type

[**CompositePriceResponse**](CompositePriceResponse.md)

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
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_license_token**
> LicenseUploadResponse update_license_token(uuid, request)

Update License Token/ID/Code

If you want to bring your own license (BYOL), you can use this API to post or update a license token after a virtual device is created.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.license_update_request import LicenseUpdateRequest
from equinix.services.networkedgev1.models.license_upload_response import LicenseUploadResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a virtual device
    request = equinix.services.networkedgev1.LicenseUpdateRequest() # LicenseUpdateRequest | License token

    try:
        # Update License Token/ID/Code
        api_response = api_instance.update_license_token(uuid, request)
        print("The response of AvailabilityAndMetrosApi->update_license_token:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->update_license_token: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a virtual device | 
 **request** | [**LicenseUpdateRequest**](LicenseUpdateRequest.md)| License token | 

### Return type

[**LicenseUploadResponse**](LicenseUploadResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Accepted |  -  |
**400** | Bad Request |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_file**
> FileUploadResponse upload_file(file, metro_code, device_type_code, process_type, device_management_type=device_management_type, license_type=license_type)

Upload File

Uploads a license or an initialization file. You can use this API to upload your bootstrap file generated from the Aviatrix controller portal. The response includes the unique ID of the uploaded file.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_type_code import DeviceTypeCode
from equinix.services.networkedgev1.models.file_upload_request_device_management_type import FileUploadRequestDeviceManagementType
from equinix.services.networkedgev1.models.file_upload_request_license_type import FileUploadRequestLicenseType
from equinix.services.networkedgev1.models.file_upload_request_process_type import FileUploadRequestProcessType
from equinix.services.networkedgev1.models.file_upload_response import FileUploadResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    file = None # bytearray | A license or a cloud_init file.
    metro_code = 'metro_code_example' # str | Two-letter metro code.
    device_type_code = equinix.services.networkedgev1.DeviceTypeCode() # DeviceTypeCode | 
    process_type = equinix.services.networkedgev1.FileUploadRequestProcessType() # FileUploadRequestProcessType | 
    device_management_type = equinix.services.networkedgev1.FileUploadRequestDeviceManagementType() # FileUploadRequestDeviceManagementType |  (optional)
    license_type = equinix.services.networkedgev1.FileUploadRequestLicenseType() # FileUploadRequestLicenseType |  (optional)

    try:
        # Upload File
        api_response = api_instance.upload_file(file, metro_code, device_type_code, process_type, device_management_type=device_management_type, license_type=license_type)
        print("The response of AvailabilityAndMetrosApi->upload_file:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->upload_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | **bytearray**| A license or a cloud_init file. | 
 **metro_code** | **str**| Two-letter metro code. | 
 **device_type_code** | [**DeviceTypeCode**](DeviceTypeCode.md)|  | 
 **process_type** | [**FileUploadRequestProcessType**](FileUploadRequestProcessType.md)|  | 
 **device_management_type** | [**FileUploadRequestDeviceManagementType**](FileUploadRequestDeviceManagementType.md)|  | [optional] 
 **license_type** | [**FileUploadRequestLicenseType**](FileUploadRequestLicenseType.md)|  | [optional] 

### Return type

[**FileUploadResponse**](FileUploadResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_license**
> LicenseUploadResponse upload_license(metro_code, device_type_code, license_type, file, project_id=project_id)

Upload License File

In case you want to bring your own license (BYOL), you can use this API to post a license file before creating a virtual device.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.device_type_code import DeviceTypeCode
from equinix.services.networkedgev1.models.license_upload_response import LicenseUploadResponse
from equinix.services.networkedgev1.models.upload_license_license_type_parameter import UploadLicenseLicenseTypeParameter
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    metro_code = 'SV' # str | Two-letter metro code where the device will be created.
    device_type_code = equinix.services.networkedgev1.DeviceTypeCode() # DeviceTypeCode | Device type code (e.g., C8000V).
    license_type = equinix.services.networkedgev1.UploadLicenseLicenseTypeParameter() # UploadLicenseLicenseTypeParameter | Type of license (e.g., BYOL).
    file = None # bytearray | License file
    project_id = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectId is different from default projectId, must pass a projectId parameter (optional)

    try:
        # Upload License File
        api_response = api_instance.upload_license(metro_code, device_type_code, license_type, file, project_id=project_id)
        print("The response of AvailabilityAndMetrosApi->upload_license:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->upload_license: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **metro_code** | **str**| Two-letter metro code where the device will be created. | 
 **device_type_code** | [**DeviceTypeCode**](.md)| Device type code (e.g., C8000V). | 
 **license_type** | [**UploadLicenseLicenseTypeParameter**](.md)| Type of license (e.g., BYOL). | 
 **file** | **bytearray**| License file | 
 **project_id** | **str**| If projectId is different from default projectId, must pass a projectId parameter | [optional] 

### Return type

[**LicenseUploadResponse**](LicenseUploadResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upload_license_for_device**
> LicenseUploadResponse upload_license_for_device(uuid, file, project_id=project_id)

Upload License for a Virtual Device

In case you want to bring your own license and have already created a virtual device, use this API to post a license file. You can also use this API to renew a license that is about to expire.

### Example

* Bearer (JWT) Authentication (BearerAuth):

```python
import equinix.services.networkedgev1
from equinix.services.networkedgev1.models.license_upload_response import LicenseUploadResponse
from equinix.services.networkedgev1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.networkedgev1.Configuration(
    host = "https://api.equinix.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = equinix.services.networkedgev1.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with equinix.services.networkedgev1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.networkedgev1.AvailabilityAndMetrosApi(api_client)
    uuid = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | Unique Id of a virtual device
    file = None # bytearray | License file
    project_id = '3da0a663-20d9-4b8f-8c5d-d5cf706840c8' # str | If projectId is different from default projectId, must pass a projectId parameter (optional)

    try:
        # Upload License for a Virtual Device
        api_response = api_instance.upload_license_for_device(uuid, file, project_id=project_id)
        print("The response of AvailabilityAndMetrosApi->upload_license_for_device:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AvailabilityAndMetrosApi->upload_license_for_device: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uuid** | **str**| Unique Id of a virtual device | 
 **file** | **bytearray**| License file | 
 **project_id** | **str**| If projectId is different from default projectId, must pass a projectId parameter | [optional] 

### Return type

[**LicenseUploadResponse**](LicenseUploadResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**500** | Internal Server Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

