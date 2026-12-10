# OrderSignature


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signatory** | [**OrderSignatureSignatory**](OrderSignatureSignatory.md) |  | 
**delegate** | [**OrderSignatureDelegate**](OrderSignatureDelegate.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.order_signature import OrderSignature

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSignature from a JSON string
order_signature_instance = OrderSignature.from_json(json)
# print the JSON string representation of the object
print(OrderSignature.to_json())

# convert the object into a dict
order_signature_dict = order_signature_instance.to_dict()
# create an instance of OrderSignature from a dict
order_signature_from_dict = OrderSignature.from_dict(order_signature_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


