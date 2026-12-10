# Layer1DeinstallRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_reference_id** | **str** | Customer Reference Identifier / External Reference Identifier | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**contacts** | [**List[Layer1CreateContactsInner]**](Layer1CreateContactsInner.md) |  | [optional] 
**attachments** | [**List[AttachmentRequest]**](AttachmentRequest.md) | File(s) attached to the layer #1 connections | [optional] 
**description** | **str** | Description of deinstallation | [optional] 
**details** | [**List[Layer1DeinstallDetails]**](Layer1DeinstallDetails.md) |  layer #1 connections details | 
**removal_date** | **date** | Equinix will aim to terminate this Cross Connect at this date subjected to operation availability. | 

## Example

```python
from equinix.services.crossconnectsv2.models.layer1_deinstall_request import Layer1DeinstallRequest

# TODO update the JSON string below
json = "{}"
# create an instance of Layer1DeinstallRequest from a JSON string
layer1_deinstall_request_instance = Layer1DeinstallRequest.from_json(json)
# print the JSON string representation of the object
print(Layer1DeinstallRequest.to_json())

# convert the object into a dict
layer1_deinstall_request_dict = layer1_deinstall_request_instance.to_dict()
# create an instance of Layer1DeinstallRequest from a dict
layer1_deinstall_request_from_dict = Layer1DeinstallRequest.from_dict(layer1_deinstall_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


