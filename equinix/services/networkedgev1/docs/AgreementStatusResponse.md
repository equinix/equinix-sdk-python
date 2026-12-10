# AgreementStatusResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_message** | **str** | Error message if agreement is invalid | [optional] 
**is_valid** | **bool** | Whether the agreement is valid | 
**terms** | **str** | Agreement terms | [optional] 
**terms_version_id** | **str** | Agreement terms version ID | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.agreement_status_response import AgreementStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgreementStatusResponse from a JSON string
agreement_status_response_instance = AgreementStatusResponse.from_json(json)
# print the JSON string representation of the object
print(AgreementStatusResponse.to_json())

# convert the object into a dict
agreement_status_response_dict = agreement_status_response_instance.to_dict()
# create an instance of AgreementStatusResponse from a dict
agreement_status_response_from_dict = AgreementStatusResponse.from_dict(agreement_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


