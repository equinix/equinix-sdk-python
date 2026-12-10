# OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cage** | **str** |  | [optional] 
**account_number** | **str** |  | [optional] 
**cabinets** | [**List[OrderItemResponseSuccessesInnerIbxLocationCageDetailsInnerCabinetsInner]**](OrderItemResponseSuccessesInnerIbxLocationCageDetailsInnerCabinetsInner.md) |  | [optional] 

## Example

```python
from equinix.services.workvisitv1.models.order_item_response_successes_inner_ibx_location_cage_details_inner import OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner

# TODO update the JSON string below
json = "{}"
# create an instance of OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner from a JSON string
order_item_response_successes_inner_ibx_location_cage_details_inner_instance = OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner.from_json(json)
# print the JSON string representation of the object
print(OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner.to_json())

# convert the object into a dict
order_item_response_successes_inner_ibx_location_cage_details_inner_dict = order_item_response_successes_inner_ibx_location_cage_details_inner_instance.to_dict()
# create an instance of OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner from a dict
order_item_response_successes_inner_ibx_location_cage_details_inner_from_dict = OrderItemResponseSuccessesInnerIbxLocationCageDetailsInner.from_dict(order_item_response_successes_inner_ibx_location_cage_details_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


