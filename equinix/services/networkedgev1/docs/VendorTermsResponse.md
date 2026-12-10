# VendorTermsResponse

Response containing vendor terms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms** | **str** | Vendor terms URL | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.vendor_terms_response import VendorTermsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of VendorTermsResponse from a JSON string
vendor_terms_response_instance = VendorTermsResponse.from_json(json)
# print the JSON string representation of the object
print(VendorTermsResponse.to_json())

# convert the object into a dict
vendor_terms_response_dict = vendor_terms_response_instance.to_dict()
# create an instance of VendorTermsResponse from a dict
vendor_terms_response_from_dict = VendorTermsResponse.from_dict(vendor_terms_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


