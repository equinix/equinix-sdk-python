# PurchaseOrderAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_number** | **str** | Customer billing account number | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.purchase_order_account import PurchaseOrderAccount

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseOrderAccount from a JSON string
purchase_order_account_instance = PurchaseOrderAccount.from_json(json)
# print the JSON string representation of the object
print(PurchaseOrderAccount.to_json())

# convert the object into a dict
purchase_order_account_dict = purchase_order_account_instance.to_dict()
# create an instance of PurchaseOrderAccount from a dict
purchase_order_account_from_dict = PurchaseOrderAccount.from_dict(purchase_order_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


