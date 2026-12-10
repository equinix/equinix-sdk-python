# ServiceOrderRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**contacts** | [**List[ServiceOrderContact]**](ServiceOrderContact.md) |  | [optional] 
**draft** | **bool** |  | [optional] [default to False]
**purchase_order** | [**ServicePurchaseOrder**](ServicePurchaseOrder.md) |  | [optional] 
**reference_number** | **str** |  | [optional] 
**signature** | [**OrderSignatureRequest**](OrderSignatureRequest.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_order_request import ServiceOrderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceOrderRequest from a JSON string
service_order_request_instance = ServiceOrderRequest.from_json(json)
# print the JSON string representation of the object
print(ServiceOrderRequest.to_json())

# convert the object into a dict
service_order_request_dict = service_order_request_instance.to_dict()
# create an instance of ServiceOrderRequest from a dict
service_order_request_from_dict = ServiceOrderRequest.from_dict(service_order_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


