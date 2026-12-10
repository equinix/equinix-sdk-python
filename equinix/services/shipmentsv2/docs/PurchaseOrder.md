# PurchaseOrder

Purchase order required only when the Account PO Bareing

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PurchaseOrderType**](PurchaseOrderType.md) |  | 
**number** | **str** | Purchase order number is applicable when &#x60;type&#x60; is &#x60;EXISTING&#x60; or &#x60;NEW&#x60;. | [optional] 
**amount** | **float** | The purchase order amount. This is only applicable when &#x60;type&#x60; is &#x60;NEW&#x60; | [optional] 
**start_date** | **date** | The start date for which the purchase order is valid for. This is only applicable when &#x60;type&#x60; is &#x60;NEW&#x60; | [optional] 
**end_date** | **date** | The end date for which the purchase order is valid for. This is only applicable when &#x60;type&#x60; is &#x60;NEW&#x60;. | [optional] 
**attachment_id** | **str** | Attachment ID of Purchase Order document. | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.purchase_order import PurchaseOrder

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


