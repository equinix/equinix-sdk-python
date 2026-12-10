# ServiceOrder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactItem]**](ContactItem.md) |  | [optional] 
**purchase_order** | [**ServicePurchaseOrder**](ServicePurchaseOrder.md) |  | [optional] 
**reference_number** | **str** |  | [optional] 
**signature** | [**OrderSignature**](OrderSignature.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.service_order import ServiceOrder

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceOrder from a JSON string
service_order_instance = ServiceOrder.from_json(json)
# print the JSON string representation of the object
print(ServiceOrder.to_json())

# convert the object into a dict
service_order_dict = service_order_instance.to_dict()
# create an instance of ServiceOrder from a dict
service_order_from_dict = ServiceOrder.from_dict(service_order_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


