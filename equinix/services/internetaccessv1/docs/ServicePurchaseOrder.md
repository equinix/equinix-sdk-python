# ServicePurchaseOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**PurchaseOrderType**](PurchaseOrderType.md) |  | [optional] 
**number** | **str** | Purchase order number  | 
**amount** | **float** | Amount | [optional] 
**start_date** | **date** | Start date in YYYY-MM-DD format | [optional] 
**end_date** | **date** | End date in YYYY-MM-DD format | [optional] 
**description** | **str** | Purchase order description | [optional] 
**attachment** | [**ServicePurchaseOrderAttachment**](ServicePurchaseOrderAttachment.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_purchase_order import ServicePurchaseOrder

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePurchaseOrder from a JSON string
service_purchase_order_instance = ServicePurchaseOrder.from_json(json)
# print the JSON string representation of the object
print(ServicePurchaseOrder.to_json())

# convert the object into a dict
service_purchase_order_dict = service_purchase_order_instance.to_dict()
# create an instance of ServicePurchaseOrder from a dict
service_purchase_order_from_dict = ServicePurchaseOrder.from_dict(service_purchase_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


