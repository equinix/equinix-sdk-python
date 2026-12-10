# PurchaseOrder

Use this model to pass purchase order reference information. When purchase order selection type is EXEMTED, number is not required

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **str** | Purchase Order Number | [optional] 
**purchase_order_type** | [**PurchaseOrderPurchaseOrderType**](PurchaseOrderPurchaseOrderType.md) |  | 

## Example

```python
from equinix.services.smarthandsv1.models.purchase_order import PurchaseOrder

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


