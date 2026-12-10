# AccountBilling


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signature_required** | **bool** | Whether the signature is required | 
**po_exempted** | **bool** | Whether the purchase order has been exempted | 
**po_bearing** | **bool** | Whether the purchase order is required | 
**currency** | [**CurrencyCode**](CurrencyCode.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.account_billing import AccountBilling

# TODO update the JSON string below
json = "{}"
# create an instance of AccountBilling from a JSON string
account_billing_instance = AccountBilling.from_json(json)
# print the JSON string representation of the object
print(AccountBilling.to_json())

# convert the object into a dict
account_billing_dict = account_billing_instance.to_dict()
# create an instance of AccountBilling from a dict
account_billing_from_dict = AccountBilling.from_dict(account_billing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


