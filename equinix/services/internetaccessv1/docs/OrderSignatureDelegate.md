# OrderSignatureDelegate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**email** | **str** | Email address that the signature request should be sent to in case of DELEGATE signature  | 

## Example

```python
from equinix.services.internetaccessv1.models.order_signature_delegate import OrderSignatureDelegate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSignatureDelegate from a JSON string
order_signature_delegate_instance = OrderSignatureDelegate.from_json(json)
# print the JSON string representation of the object
print(OrderSignatureDelegate.to_json())

# convert the object into a dict
order_signature_delegate_dict = order_signature_delegate_instance.to_dict()
# create an instance of OrderSignatureDelegate from a dict
order_signature_delegate_from_dict = OrderSignatureDelegate.from_dict(order_signature_delegate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


