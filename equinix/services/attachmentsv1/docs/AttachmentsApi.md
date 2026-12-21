# equinix.services.attachmentsv1.AttachmentsApi

All URIs are relative to *https://api.equinix.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_attachment**](AttachmentsApi.md#create_attachment) | **POST** /v1/attachments/file | Upload a Multipart File
[**delete_attachment**](AttachmentsApi.md#delete_attachment) | **DELETE** /v1/attachments/{attachmentId} | Delete Attachment by Id
[**get_attached_file**](AttachmentsApi.md#get_attached_file) | **GET** /v1/attachments/{attachmentId}/file | Download Attachment File
[**get_attachment**](AttachmentsApi.md#get_attachment) | **GET** /v1/attachments/{attachmentId} | Get Attachment by Id
[**get_attachments**](AttachmentsApi.md#get_attachments) | **GET** /v1/attachments | Get List of Attachments


# **create_attachment**
> Attachment create_attachment(authorization, upload_file, purpose=purpose)

Upload a Multipart File

This method can be used to upload an attachment as a multipart file.

### Example


```python
import equinix.services.attachmentsv1
from equinix.services.attachmentsv1.models.attachment import Attachment
from equinix.services.attachmentsv1.models.create_attachment_purpose_parameter import CreateAttachmentPurposeParameter
from equinix.services.attachmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.attachmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.attachmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.attachmentsv1.AttachmentsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.
    upload_file = None # bytes | The file to be uploaded
    purpose = equinix.services.attachmentsv1.CreateAttachmentPurposeParameter() # CreateAttachmentPurposeParameter | Purpose of the file is uploaded. [ ex. LOA is for Cross connect, PO is for Purchar order ] (optional)

    try:
        # Upload a Multipart File
        api_response = api_instance.create_attachment(authorization, upload_file, purpose=purpose)
        print("The response of AttachmentsApi->create_attachment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttachmentsApi->create_attachment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 
 **upload_file** | **bytes**| The file to be uploaded | 
 **purpose** | [**CreateAttachmentPurposeParameter**](.md)| Purpose of the file is uploaded. [ ex. LOA is for Cross connect, PO is for Purchar order ] | [optional] 

### Return type

[**Attachment**](Attachment.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**405** | method not allowed |  -  |
**500** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_attachment**
> Status delete_attachment(attachment_id, authorization)

Delete Attachment by Id

This method deletes the attachment with a specific id value.

### Example


```python
import equinix.services.attachmentsv1
from equinix.services.attachmentsv1.models.status import Status
from equinix.services.attachmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.attachmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.attachmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.attachmentsv1.AttachmentsApi(api_client)
    attachment_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The id of the attachment.
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.

    try:
        # Delete Attachment by Id
        api_response = api_instance.delete_attachment(attachment_id, authorization)
        print("The response of AttachmentsApi->delete_attachment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttachmentsApi->delete_attachment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **attachment_id** | **UUID**| The id of the attachment. | 
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 

### Return type

[**Status**](Status.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**405** | method not allowed |  -  |
**500** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_attached_file**
> get_attached_file(attachment_id, authorization)

Download Attachment File

This method gets the binary file attachment with a specific attachment id value.

### Example


```python
import equinix.services.attachmentsv1
from equinix.services.attachmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.attachmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.attachmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.attachmentsv1.AttachmentsApi(api_client)
    attachment_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The id of the attachment record you want to get binary data from.
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.

    try:
        # Download Attachment File
        api_instance.get_attached_file(attachment_id, authorization)
    except Exception as e:
        print("Exception when calling AttachmentsApi->get_attached_file: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **attachment_id** | **UUID**| The id of the attachment record you want to get binary data from. | 
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | FileName will be mentioned in the CONTENT_DISPOSITION Header, File will be downloaded automatically if used browser |  -  |
**404** |  |  -  |
**403** |  |  -  |
**500** |  |  -  |
**503** |  |  -  |
**405** | method not allowed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_attachment**
> Attachment get_attachment(attachment_id, authorization)

Get Attachment by Id

This method gets the metadata for the attachment file with a specific. attachment id value.


### Example


```python
import equinix.services.attachmentsv1
from equinix.services.attachmentsv1.models.attachment import Attachment
from equinix.services.attachmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.attachmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.attachmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.attachmentsv1.AttachmentsApi(api_client)
    attachment_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | The id of the attachment.
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.

    try:
        # Get Attachment by Id
        api_response = api_instance.get_attachment(attachment_id, authorization)
        print("The response of AttachmentsApi->get_attachment:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttachmentsApi->get_attachment: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **attachment_id** | **UUID**| The id of the attachment. | 
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 

### Return type

[**Attachment**](Attachment.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**404** |  |  -  |
**403** |  |  -  |
**500** |  |  -  |
**503** |  |  -  |
**405** | method not allowed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_attachments**
> Records get_attachments(authorization, offset=offset, limit=limit, attachment_ids=attachment_ids)

Get List of Attachments

This method gets the metadata for multiple attachments. The response is paginated and will output limited number of records per page.

### Example


```python
import equinix.services.attachmentsv1
from equinix.services.attachmentsv1.models.records import Records
from equinix.services.attachmentsv1.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.equinix.com
# See configuration.py for a list of all supported configuration parameters.
configuration = equinix.services.attachmentsv1.Configuration(
    host = "https://api.equinix.com"
)


# Enter a context with an instance of the API client
with equinix.services.attachmentsv1.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = equinix.services.attachmentsv1.AttachmentsApi(api_client)
    authorization = 'authorization_example' # str | Specify the Access token with prefix 'Bearer '.
    offset = 0 # int | Page number to skip the results (optional) (default to 0)
    limit = 20 # int | Number of expected records in the response (optional) (default to 20)
    attachment_ids = ['attachment_ids_example'] # List[str] | Comma separated attachment ids to search (optional)

    try:
        # Get List of Attachments
        api_response = api_instance.get_attachments(authorization, offset=offset, limit=limit, attachment_ids=attachment_ids)
        print("The response of AttachmentsApi->get_attachments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AttachmentsApi->get_attachments: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authorization** | **str**| Specify the Access token with prefix &#39;Bearer &#39;. | 
 **offset** | **int**| Page number to skip the results | [optional] [default to 0]
 **limit** | **int**| Number of expected records in the response | [optional] [default to 20]
 **attachment_ids** | [**List[str]**](str.md)| Comma separated attachment ids to search | [optional] 

### Return type

[**Records**](Records.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**500** |  |  -  |
**503** |  |  -  |
**405** | method not allowed |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

