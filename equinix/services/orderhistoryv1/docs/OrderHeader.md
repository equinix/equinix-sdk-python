# OrderHeader


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_number** | **str** | Order number | [optional] 
**type** | **List[str]** | List Of Proudcts Ordered in the Order. | [optional] 
**order_status** | [**OrderHeaderStatusEnum**](OrderHeaderStatusEnum.md) |  | [optional] 
**created_at** | **str** | Order Created DateTime in ISO Date Format | [optional] 
**account** | [**Account**](Account.md) |  | [optional] 
**ordering_contact** | [**OrderingContact**](OrderingContact.md) |  | [optional] 
**notification_contact** | [**NotificationContact**](NotificationContact.md) |  | [optional] 
**ibx** | **List[str]** | List of ibxs for the order lines. | [optional] 
**customer_reference_numbers** | **List[str]** | List of customer reference numbers for the order lines. | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.order_header import OrderHeader

# TODO update the JSON string below
json = "{}"
# create an instance of OrderHeader from a JSON string
order_header_instance = OrderHeader.from_json(json)
# print the JSON string representation of the object
print(OrderHeader.to_json())

# convert the object into a dict
order_header_dict = order_header_instance.to_dict()
# create an instance of OrderHeader from a dict
order_header_from_dict = OrderHeader.from_dict(order_header_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


