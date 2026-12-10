# OrderPurchaseOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** |  | 
**number** | **str** |  | 
**type** | [**OrderPurchaseOrderAllOfType**](OrderPurchaseOrderAllOfType.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.order_purchase_order import OrderPurchaseOrder

# TODO update the JSON string below
json = "{}"
# create an instance of OrderPurchaseOrder from a JSON string
order_purchase_order_instance = OrderPurchaseOrder.from_json(json)
# print the JSON string representation of the object
print(OrderPurchaseOrder.to_json())

# convert the object into a dict
order_purchase_order_dict = order_purchase_order_instance.to_dict()
# create an instance of OrderPurchaseOrder from a dict
order_purchase_order_from_dict = OrderPurchaseOrder.from_dict(order_purchase_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


