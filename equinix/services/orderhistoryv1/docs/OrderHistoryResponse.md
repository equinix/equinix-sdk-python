# OrderHistoryResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | [**List[OrderHeader]**](OrderHeader.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
**page** | [**PageDetailsForResponse**](PageDetailsForResponse.md) |  | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.order_history_response import OrderHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OrderHistoryResponse from a JSON string
order_history_response_instance = OrderHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(OrderHistoryResponse.to_json())

# convert the object into a dict
order_history_response_dict = order_history_response_instance.to_dict()
# create an instance of OrderHistoryResponse from a dict
order_history_response_from_dict = OrderHistoryResponse.from_dict(order_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


