# PaymentInstructionsCheck


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | Name of Bank for check payment. | [optional] 
**bank_address** | [**BankAddressDetails**](BankAddressDetails.md) |  | [optional] 

## Example

```python
from equinix.services.billingv2.models.payment_instructions_check import PaymentInstructionsCheck

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentInstructionsCheck from a JSON string
payment_instructions_check_instance = PaymentInstructionsCheck.from_json(json)
# print the JSON string representation of the object
print(PaymentInstructionsCheck.to_json())

# convert the object into a dict
payment_instructions_check_dict = payment_instructions_check_instance.to_dict()
# create an instance of PaymentInstructionsCheck from a dict
payment_instructions_check_from_dict = PaymentInstructionsCheck.from_dict(payment_instructions_check_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


