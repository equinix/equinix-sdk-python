# OrderItemResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successes** | [**List[OrderItemResponseSuccessesInner]**](OrderItemResponseSuccessesInner.md) |  | [optional] 

## Example

```python
from equinix.services.workvisitv1.models.order_item_response import OrderItemResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OrderItemResponse from a JSON string
order_item_response_instance = OrderItemResponse.from_json(json)
# print the JSON string representation of the object
print(OrderItemResponse.to_json())

# convert the object into a dict
order_item_response_dict = order_item_response_instance.to_dict()
# create an instance of OrderItemResponse from a dict
order_item_response_from_dict = OrderItemResponse.from_dict(order_item_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


