# PrivateBetaAccessRequest

Private beta access request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | Email of the user submitting a request. | 
**company_name** | **str** | Name of the company of user submitting a request. | 

## Example

```python
from equinix.services.diloav1.models.private_beta_access_request import PrivateBetaAccessRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PrivateBetaAccessRequest from a JSON string
private_beta_access_request_instance = PrivateBetaAccessRequest.from_json(json)
# print the JSON string representation of the object
print(PrivateBetaAccessRequest.to_json())

# convert the object into a dict
private_beta_access_request_dict = private_beta_access_request_instance.to_dict()
# create an instance of PrivateBetaAccessRequest from a dict
private_beta_access_request_from_dict = PrivateBetaAccessRequest.from_dict(private_beta_access_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


