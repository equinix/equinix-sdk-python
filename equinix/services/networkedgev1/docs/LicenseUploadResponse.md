# LicenseUploadResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_id** | **str** | The unique ID of the uploaded license file. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.license_upload_response import LicenseUploadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LicenseUploadResponse from a JSON string
license_upload_response_instance = LicenseUploadResponse.from_json(json)
# print the JSON string representation of the object
print(LicenseUploadResponse.to_json())

# convert the object into a dict
license_upload_response_dict = license_upload_response_instance.to_dict()
# create an instance of LicenseUploadResponse from a dict
license_upload_response_from_dict = LicenseUploadResponse.from_dict(license_upload_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


