# PurchaseOrderReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Purchase Order URI | 
**type** | [**PurchaseOrderReadModelType**](PurchaseOrderReadModelType.md) |  | 
**number** | **str** | Purchase Order number | 

## Example

```python
from equinix.services.internetaccessv1.models.purchase_order_read_model import PurchaseOrderReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseOrderReadModel from a JSON string
purchase_order_read_model_instance = PurchaseOrderReadModel.from_json(json)
# print the JSON string representation of the object
print(PurchaseOrderReadModel.to_json())

# convert the object into a dict
purchase_order_read_model_dict = purchase_order_read_model_instance.to_dict()
# create an instance of PurchaseOrderReadModel from a dict
purchase_order_read_model_from_dict = PurchaseOrderReadModel.from_dict(purchase_order_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


