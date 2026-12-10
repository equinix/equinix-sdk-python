# OrderSignatureRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signatory** | [**OrderSignatureSignatory**](OrderSignatureSignatory.md) |  | 
**delegate** | [**OrderSignatureDelegateRequest**](OrderSignatureDelegateRequest.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.order_signature_request import OrderSignatureRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSignatureRequest from a JSON string
order_signature_request_instance = OrderSignatureRequest.from_json(json)
# print the JSON string representation of the object
print(OrderSignatureRequest.to_json())

# convert the object into a dict
order_signature_request_dict = order_signature_request_instance.to_dict()
# create an instance of OrderSignatureRequest from a dict
order_signature_request_from_dict = OrderSignatureRequest.from_dict(order_signature_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


