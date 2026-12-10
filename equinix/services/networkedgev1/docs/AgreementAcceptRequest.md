# AgreementAcceptRequest

Request to accept an agreement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Account number. | [optional] 
**apttus_id** | **str** | The version number of the agreement. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.agreement_accept_request import AgreementAcceptRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AgreementAcceptRequest from a JSON string
agreement_accept_request_instance = AgreementAcceptRequest.from_json(json)
# print the JSON string representation of the object
print(AgreementAcceptRequest.to_json())

# convert the object into a dict
agreement_accept_request_dict = agreement_accept_request_instance.to_dict()
# create an instance of AgreementAcceptRequest from a dict
agreement_accept_request_from_dict = AgreementAcceptRequest.from_dict(agreement_accept_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


