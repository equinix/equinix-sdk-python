# LicenseUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.license_update_request import LicenseUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LicenseUpdateRequest from a JSON string
license_update_request_instance = LicenseUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(LicenseUpdateRequest.to_json())

# convert the object into a dict
license_update_request_dict = license_update_request_instance.to_dict()
# create an instance of LicenseUpdateRequest from a dict
license_update_request_from_dict = LicenseUpdateRequest.from_dict(license_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


