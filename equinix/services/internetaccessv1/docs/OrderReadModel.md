# OrderReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Order URI | 
**uuid** | **UUID** | Order identifier | 
**type** | [**OrderReadModelType**](OrderReadModelType.md) |  | 
**draft** | **bool** | Describes if the service is a draft | 
**status** | [**OrderReadModelStatus**](OrderReadModelStatus.md) |  | 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | 
**number** | **str** | Order number | 
**purchase_order** | [**PurchaseOrderReadModel**](PurchaseOrderReadModel.md) |  | [optional] 
**contacts** | [**List[ContactItem]**](ContactItem.md) |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.order_read_model import OrderReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of OrderReadModel from a JSON string
order_read_model_instance = OrderReadModel.from_json(json)
# print the JSON string representation of the object
print(OrderReadModel.to_json())

# convert the object into a dict
order_read_model_dict = order_read_model_instance.to_dict()
# create an instance of OrderReadModel from a dict
order_read_model_from_dict = OrderReadModel.from_dict(order_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


