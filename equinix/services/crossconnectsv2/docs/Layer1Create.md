# Layer1Create

A layer 1 Physical interconnections establishment between aSide and zSide

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_reference_id** | **str** | Customer Reference Identifier / External Reference Identifier | [optional] 
**attachments** | [**List[AttachmentRequest]**](AttachmentRequest.md) | File(s) attached to the Cross Connect | [optional] 
**description** | **str** | Description of Cross Connect | [optional] 
**expedite_date_time** | **datetime** | Expedite orders are delivered within the next 2 - 24 hours. Value must be in ISO-8601 UTC timezone format. | [optional] 
**details** | [**List[Layer1Details]**](Layer1Details.md) | Cross connections details | 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**contacts** | [**List[Layer1CreateContactsInner]**](Layer1CreateContactsInner.md) |  | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.layer1_create import Layer1Create

# TODO update the JSON string below
json = "{}"
# create an instance of Layer1Create from a JSON string
layer1_create_instance = Layer1Create.from_json(json)
# print the JSON string representation of the object
print(Layer1Create.to_json())

# convert the object into a dict
layer1_create_dict = layer1_create_instance.to_dict()
# create an instance of Layer1Create from a dict
layer1_create_from_dict = Layer1Create.from_dict(layer1_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


