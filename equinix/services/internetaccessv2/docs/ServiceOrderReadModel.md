# ServiceOrderReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactItem]**](ContactItem.md) |  | [optional] 
**purchase_order** | [**ServicePurchaseOrder**](ServicePurchaseOrder.md) |  | [optional] 
**reference_number** | **str** |  | [optional] 
**signature** | [**OrderSignature**](OrderSignature.md) |  | [optional] 
**href** | **str** | Order URI | 
**uuid** | **UUID** |  | 
**type** | [**ServiceOrderType**](ServiceOrderType.md) |  | 
**status** | [**ServiceOrderStatus**](ServiceOrderStatus.md) |  | 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | 
**number** | **str** | Order number | 

## Example

```python
from equinix.services.internetaccessv2.models.service_order_read_model import ServiceOrderReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceOrderReadModel from a JSON string
service_order_read_model_instance = ServiceOrderReadModel.from_json(json)
# print the JSON string representation of the object
print(ServiceOrderReadModel.to_json())

# convert the object into a dict
service_order_read_model_dict = service_order_read_model_instance.to_dict()
# create an instance of ServiceOrderReadModel from a dict
service_order_read_model_from_dict = ServiceOrderReadModel.from_dict(service_order_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


