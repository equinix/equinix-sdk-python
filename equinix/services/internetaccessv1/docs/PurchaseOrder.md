# PurchaseOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PurchaseOrderType**](PurchaseOrderType.md) |  | 
**number** | **str** | Purchase order number | 
**account** | [**PurchaseOrderAccount**](PurchaseOrderAccount.md) |  | 
**categories** | [**List[PurchaseOrderCategoriesInner]**](PurchaseOrderCategoriesInner.md) |  | 
**locations** | [**List[PurchaseOrderLocations]**](PurchaseOrderLocations.md) |  | 
**amount** | **float** | Amount | 
**start_date** | **date** | Start date in YYYY-MM-DD format | [optional] 
**end_date** | **date** | End date in YYYY-MM-DD format | [optional] 
**description** | **str** | Purchase order description | [optional] 
**draft** | **bool** | Is draft | 
**status** | [**PurchaseOrderStatus**](PurchaseOrderStatus.md) |  | [optional] 
**currency** | [**CurrencyCode**](CurrencyCode.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.purchase_order import PurchaseOrder

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseOrder from a JSON string
purchase_order_instance = PurchaseOrder.from_json(json)
# print the JSON string representation of the object
print(PurchaseOrder.to_json())

# convert the object into a dict
purchase_order_dict = purchase_order_instance.to_dict()
# create an instance of PurchaseOrder from a dict
purchase_order_from_dict = PurchaseOrder.from_dict(purchase_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


