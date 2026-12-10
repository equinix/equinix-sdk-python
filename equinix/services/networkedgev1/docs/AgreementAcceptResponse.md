# AgreementAcceptResponse

Response for agreement acceptance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**AgreementAcceptResponseStatus**](AgreementAcceptResponseStatus.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.agreement_accept_response import AgreementAcceptResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AgreementAcceptResponse from a JSON string
agreement_accept_response_instance = AgreementAcceptResponse.from_json(json)
# print the JSON string representation of the object
print(AgreementAcceptResponse.to_json())

# convert the object into a dict
agreement_accept_response_dict = agreement_accept_response_instance.to_dict()
# create an instance of AgreementAcceptResponse from a dict
agreement_accept_response_from_dict = AgreementAcceptResponse.from_dict(agreement_accept_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


