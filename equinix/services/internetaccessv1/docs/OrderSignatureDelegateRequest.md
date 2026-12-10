# OrderSignatureDelegateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**email** | **str** | Email address that the signature request should be sent to in case of DELEGATE signature  | 

## Example

```python
from equinix.services.internetaccessv1.models.order_signature_delegate_request import OrderSignatureDelegateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSignatureDelegateRequest from a JSON string
order_signature_delegate_request_instance = OrderSignatureDelegateRequest.from_json(json)
# print the JSON string representation of the object
print(OrderSignatureDelegateRequest.to_json())

# convert the object into a dict
order_signature_delegate_request_dict = order_signature_delegate_request_instance.to_dict()
# create an instance of OrderSignatureDelegateRequest from a dict
order_signature_delegate_request_from_dict = OrderSignatureDelegateRequest.from_dict(order_signature_delegate_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


