# CustomerAccount

Customer billing account data. It must be validated to ensure that (1) it can be used for ordering in the source metro and (2) the user is permitted to access the data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Customer billing account number. | 

## Example

```python
from equinix.services.internetaccessv1.models.customer_account import CustomerAccount

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerAccount from a JSON string
customer_account_instance = CustomerAccount.from_json(json)
# print the JSON string representation of the object
print(CustomerAccount.to_json())

# convert the object into a dict
customer_account_dict = customer_account_instance.to_dict()
# create an instance of CustomerAccount from a dict
customer_account_from_dict = CustomerAccount.from_dict(customer_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


