# OrdersLine

Orders Line contains information appplicable for all the orders type i.e smart hands, work visit and cross connect

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**line_id** | **str** | Unique identifier associated with line item.  | [optional] 
**parentline_id** | **str** | Unique identifier associated with &#x60;lineId&#x60;to denote hierarchy of the product. When this field is null, item considered to be at root level. | [optional] 
**rootline_id** | **str** | Unique identifier to specify root item. Useful when product order hierarchy exceeds 2. | [optional] 
**status** | **str** | The current status of the order or service | [optional] 
**description** | **str** | Description of the orders. | [optional] 
**billing_start_date_time** | **datetime** | Billing commencement date and time in UTC timezone | [optional] 
**estimated_completion_date_time** | **datetime** | The estimated completion date and time in UTC timezone | [optional] 
**unit_pricing** | [**List[Price]**](Price.md) | Unit Pricing details | [optional] 
**total_pricing** | [**List[Price]**](Price.md) | Total Pricing details | [optional] 
**product_type** | [**OrdersLineProductType**](OrdersLineProductType.md) |  | [optional] 
**product_code** | **str** | Product code associated with a particular product | [optional] 
**product_name** | **str** | Product name | [optional] 
**ibx** | **str** | Location code of Equinix datacenter | [optional] 
**cage** | **str** | Cage ID | [optional] 
**cabinets** | **List[str]** | One or more cabinets ID | [optional] 
**request_type** | [**OrdersLineRequestType**](OrdersLineRequestType.md) |  | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the Orders. To learn about including attachments in your request, see POST Attachments API. | [optional] 
**additional_info** | [**List[ProductAdditionalInfoInner]**](ProductAdditionalInfoInner.md) | This section is reserved to display product specific information | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**cancellable** | **bool** | When &#x60;true&#x60;, order can be cancelled | [optional] [default to False]
**modifiable** | **bool** | When &#x60;true&#x60;, order can be modified | [optional] 

## Example

```python
from equinix.services.ordersv2.models.orders_line import OrdersLine

# TODO update the JSON string below
json = "{}"
# create an instance of OrdersLine from a JSON string
orders_line_instance = OrdersLine.from_json(json)
# print the JSON string representation of the object
print(OrdersLine.to_json())

# convert the object into a dict
orders_line_dict = orders_line_instance.to_dict()
# create an instance of OrdersLine from a dict
orders_line_from_dict = OrdersLine.from_dict(orders_line_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


