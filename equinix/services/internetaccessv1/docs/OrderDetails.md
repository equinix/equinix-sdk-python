# OrderDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** |  | 
**uuid** | **UUID** |  | 
**type** | [**OrderType**](OrderType.md) |  | [optional] 
**contacts** | [**List[Contact]**](Contact.md) |  | [optional] 
**draft** | **bool** |  | [optional] [default to False]
**links** | [**List[Link]**](Link.md) |  | [optional] 
**purchase_order** | [**OrderPurchaseOrder**](OrderPurchaseOrder.md) |  | [optional] 
**reference_number** | **str** |  | [optional] 
**signature** | [**OrderSignature**](OrderSignature.md) |  | [optional] 
**state** | [**OrderState**](OrderState.md) |  | [optional] 
**change_log** | [**OrderChangeLog**](OrderChangeLog.md) |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**number** | **str** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.order_details import OrderDetails

# TODO update the JSON string below
json = "{}"
# create an instance of OrderDetails from a JSON string
order_details_instance = OrderDetails.from_json(json)
# print the JSON string representation of the object
print(OrderDetails.to_json())

# convert the object into a dict
order_details_dict = order_details_instance.to_dict()
# create an instance of OrderDetails from a dict
order_details_from_dict = OrderDetails.from_dict(order_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


