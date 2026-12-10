# SignaturePoliciesPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[SignaturePolicy]**](SignaturePolicy.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.signature_policies_page import SignaturePoliciesPage

# TODO update the JSON string below
json = "{}"
# create an instance of SignaturePoliciesPage from a JSON string
signature_policies_page_instance = SignaturePoliciesPage.from_json(json)
# print the JSON string representation of the object
print(SignaturePoliciesPage.to_json())

# convert the object into a dict
signature_policies_page_dict = signature_policies_page_instance.to_dict()
# create an instance of SignaturePoliciesPage from a dict
signature_policies_page_from_dict = SignaturePoliciesPage.from_dict(signature_policies_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


