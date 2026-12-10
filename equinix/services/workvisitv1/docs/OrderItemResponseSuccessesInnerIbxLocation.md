# OrderItemResponseSuccessesInnerIbxLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** |  | [optional] 
**cage_details** | [**List[OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner]**](OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner.md) |  | [optional] 

## Example

```python
from equinix.services.workvisitv1.models.order_item_response_successes_inner_ibx_location import OrderItemResponseSuccessesInnerIbxLocation

# TODO update the JSON string below
json = "{}"
# create an instance of OrderItemResponseSuccessesInnerIbxLocation from a JSON string
order_item_response_successes_inner_ibx_location_instance = OrderItemResponseSuccessesInnerIbxLocation.from_json(json)
# print the JSON string representation of the object
print(OrderItemResponseSuccessesInnerIbxLocation.to_json())

# convert the object into a dict
order_item_response_successes_inner_ibx_location_dict = order_item_response_successes_inner_ibx_location_instance.to_dict()
# create an instance of OrderItemResponseSuccessesInnerIbxLocation from a dict
order_item_response_successes_inner_ibx_location_from_dict = OrderItemResponseSuccessesInnerIbxLocation.from_dict(order_item_response_successes_inner_ibx_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


