# PaymentInstructionsElectronic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | Name of bank for electronic payment. | [optional] 
**bank_address** | [**BankAddressDetails**](BankAddressDetails.md) |  | [optional] 
**payee_name** | **str** | Equinix payee name for electronic payment. | [optional] 
**payee_account_number** | **str** | Equinix bank account number. | [optional] 
**bank_code** | **str** | Equinix international bank account number. This can be &#x60;BSB#&#x60;, &#x60;IBAN&#x60;, &#x60;CNAP&#x60;, &#x60;ABA#&#x60; depending on the region. Please refer to appendix for more information. | [optional] 
**swift_code** | **str** | Equinix SWIFT code for bank transfer | [optional] 
**sort_code** | **str** | Equinix Sort code for bank transfer | [optional] 

## Example

```python
from equinix.services.billingv2.models.payment_instructions_electronic import PaymentInstructionsElectronic

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentInstructionsElectronic from a JSON string
payment_instructions_electronic_instance = PaymentInstructionsElectronic.from_json(json)
# print the JSON string representation of the object
print(PaymentInstructionsElectronic.to_json())

# convert the object into a dict
payment_instructions_electronic_dict = payment_instructions_electronic_instance.to_dict()
# create an instance of PaymentInstructionsElectronic from a dict
payment_instructions_electronic_from_dict = PaymentInstructionsElectronic.from_dict(payment_instructions_electronic_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


