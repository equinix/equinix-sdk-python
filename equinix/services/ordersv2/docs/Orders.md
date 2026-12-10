# Orders

An order could be request, service or ticket to performs specified activity on an colo businesss

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **str** | Unique identifier of the order. | [optional] 
**account_name** | **str** | Customer account name | [optional] 
**account_number** | **str** | Customer account number | [optional] 
**quote_request_type** | [**OrdersBaseQuoteRequestType**](OrdersBaseQuoteRequestType.md) |  | [optional] 
**contacts** | [**List[Contacts]**](Contacts.md) | The related party associated with the ticket. | [optional] 
**status** | [**OrdersBaseStatus**](OrdersBaseStatus.md) |  | [optional] 
**created_date_time** | **datetime** | The order created date and time in UTC timezone. | [optional] 
**updated_date_time** | **datetime** | The order updated date and time in UTC timezone. | [optional] 
**closed_date_time** | **datetime** | The order closed date and time in UTC timezone. | [optional] 
**estimated_completion_date_time** | **datetime** | The estimated completion date and time in UTC timezone | [optional] 
**currency_code** | [**CurrencyCode**](CurrencyCode.md) |  | [optional] 
**channel** | [**OrdersBaseChannel**](OrdersBaseChannel.md) |  | [optional] 
**sub_channel** | [**OrdersBaseSubChannel**](OrdersBaseSubChannel.md) |  | [optional] 
**notes** | [**List[Note]**](Note.md) | The notes that are associated to the orders. | [optional] 
**additional_info** | [**List[ProductAdditionalInfoInner]**](ProductAdditionalInfoInner.md) | This section is reserved to display product specific information | [optional] 
**customer_reference_id** | **str** | Customer Reference Number / External Reference Number | [optional] 
**cancellable** | **bool** | When &#x60;true&#x60;, order can be cancelled. | [optional] [default to False]
**modifiable** | **bool** | When &#x60;true&#x60;, order can be modified. | [optional] [default to False]
**details** | [**List[OrdersLine]**](OrdersLine.md) |  | [optional] 

## Example

```python
from equinix.services.ordersv2.models.orders import Orders

# TODO update the JSON string below
json = "{}"
# create an instance of Orders from a JSON string
orders_instance = Orders.from_json(json)
# print the JSON string representation of the object
print(Orders.to_json())

# convert the object into a dict
orders_dict = orders_instance.to_dict()
# create an instance of Orders from a dict
orders_from_dict = Orders.from_dict(orders_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


