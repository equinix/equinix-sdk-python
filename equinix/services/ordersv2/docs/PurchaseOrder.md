# PurchaseOrder

Purchase Order

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PurchaseOrderType**](PurchaseOrderType.md) |  | [optional] 
**number** | **str** | Purchase order number | [optional] 
**closing_date** | **date** | Closing date of purchase order. | [optional] 

## Example

```python
from equinix.services.ordersv2.models.purchase_order import PurchaseOrder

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


