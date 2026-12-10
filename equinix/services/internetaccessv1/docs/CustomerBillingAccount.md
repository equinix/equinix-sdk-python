# CustomerBillingAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Billing account number  | 

## Example

```python
from equinix.services.internetaccessv1.models.customer_billing_account import CustomerBillingAccount

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerBillingAccount from a JSON string
customer_billing_account_instance = CustomerBillingAccount.from_json(json)
# print the JSON string representation of the object
print(CustomerBillingAccount.to_json())

# convert the object into a dict
customer_billing_account_dict = customer_billing_account_instance.to_dict()
# create an instance of CustomerBillingAccount from a dict
customer_billing_account_from_dict = CustomerBillingAccount.from_dict(customer_billing_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


