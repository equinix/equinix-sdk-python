# PurchaseOrdersPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[PurchaseOrder]**](PurchaseOrder.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.purchase_orders_page import PurchaseOrdersPage

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseOrdersPage from a JSON string
purchase_orders_page_instance = PurchaseOrdersPage.from_json(json)
# print the JSON string representation of the object
print(PurchaseOrdersPage.to_json())

# convert the object into a dict
purchase_orders_page_dict = purchase_orders_page_instance.to_dict()
# create an instance of PurchaseOrdersPage from a dict
purchase_orders_page_from_dict = PurchaseOrdersPage.from_dict(purchase_orders_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


