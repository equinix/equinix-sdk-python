# OrderItemResponseSuccessesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx_location** | [**OrderItemResponseSuccessesInnerIbxLocation**](OrderItemResponseSuccessesInnerIbxLocation.md) |  | [optional] 
**response** | [**OrderItemResponseSuccessesInnerResponse**](OrderItemResponseSuccessesInnerResponse.md) |  | [optional] 

## Example

```python
from equinix.services.workvisitv1.models.order_item_response_successes_inner import OrderItemResponseSuccessesInner

# TODO update the JSON string below
json = "{}"
# create an instance of OrderItemResponseSuccessesInner from a JSON string
order_item_response_successes_inner_instance = OrderItemResponseSuccessesInner.from_json(json)
# print the JSON string representation of the object
print(OrderItemResponseSuccessesInner.to_json())

# convert the object into a dict
order_item_response_successes_inner_dict = order_item_response_successes_inner_instance.to_dict()
# create an instance of OrderItemResponseSuccessesInner from a dict
order_item_response_successes_inner_from_dict = OrderItemResponseSuccessesInner.from_dict(order_item_response_successes_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


