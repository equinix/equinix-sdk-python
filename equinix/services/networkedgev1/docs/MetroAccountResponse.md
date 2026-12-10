# MetroAccountResponse

Details of a metro account

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_name** | **str** | Account name | [optional] 
**account_number** | **int** | Account number | [optional] 
**account_ucm_id** | **str** | Account UCM ID | [optional] 
**account_status** | [**MetroAccountResponseAccountStatus**](MetroAccountResponseAccountStatus.md) |  | [optional] 
**metros** | **List[str]** | An array of metros where the account is valid | [optional] 
**credit_hold** | **bool** | Whether the account has a credit hold. You cannot use an account on credit hold to create a device. | [optional] 
**reference_id** | **str** | referenceId | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.metro_account_response import MetroAccountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetroAccountResponse from a JSON string
metro_account_response_instance = MetroAccountResponse.from_json(json)
# print the JSON string representation of the object
print(MetroAccountResponse.to_json())

# convert the object into a dict
metro_account_response_dict = metro_account_response_instance.to_dict()
# create an instance of MetroAccountResponse from a dict
metro_account_response_from_dict = MetroAccountResponse.from_dict(metro_account_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


