# BankAddressDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address_line1** | **str** | Address line 1 | [optional] 
**address_line2** | **str** | Address line 2 | [optional] 

## Example

```python
from equinix.services.billingv2.models.bank_address_details import BankAddressDetails

# TODO update the JSON string below
json = "{}"
# create an instance of BankAddressDetails from a JSON string
bank_address_details_instance = BankAddressDetails.from_json(json)
# print the JSON string representation of the object
print(BankAddressDetails.to_json())

# convert the object into a dict
bank_address_details_dict = bank_address_details_instance.to_dict()
# create an instance of BankAddressDetails from a dict
bank_address_details_from_dict = BankAddressDetails.from_dict(bank_address_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


