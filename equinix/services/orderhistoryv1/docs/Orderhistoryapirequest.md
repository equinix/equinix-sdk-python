# Orderhistoryapirequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filters** | [**Filters**](Filters.md) |  | [optional] 
**source** | [**List[OrderhistoryapirequestSourceInner]**](OrderhistoryapirequestSourceInner.md) | &lt;b&gt;ORDER_NUMBER:&lt;/b&gt; Search by order number(1-123456789).&lt;br&gt;&lt;b&gt;CUSTOMER_REFERENCE_NUMBER:&lt;/b&gt; Search by customer reference number which was entered as part place order.&lt;br&gt;&lt;b&gt;TROUBLE_TICKET_NUMBER:&lt;/b&gt; Search by trouble ticket numnber(5-123456).&lt;br&gt;&lt;b&gt;WORK_ACTIVITY_NUMBER:&lt;/b&gt; Search by work order activity number(3-123456).  | [optional] 
**q** | **str** | Query value to be queried against source values(Or operation against all sources).&lt;br/&gt;Supports partial text search | [optional] 
**sorts** | [**List[Sort]**](Sort.md) |  | [optional] 
**page** | [**PageRequestModel**](PageRequestModel.md) |  | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.orderhistoryapirequest import Orderhistoryapirequest

# TODO update the JSON string below
json = "{}"
# create an instance of Orderhistoryapirequest from a JSON string
orderhistoryapirequest_instance = Orderhistoryapirequest.from_json(json)
# print the JSON string representation of the object
print(Orderhistoryapirequest.to_json())

# convert the object into a dict
orderhistoryapirequest_dict = orderhistoryapirequest_instance.to_dict()
# create an instance of Orderhistoryapirequest from a dict
orderhistoryapirequest_from_dict = Orderhistoryapirequest.from_dict(orderhistoryapirequest_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


