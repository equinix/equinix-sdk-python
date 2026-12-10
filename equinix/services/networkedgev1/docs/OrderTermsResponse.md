# OrderTermsResponse

Response containing order terms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms** | **str** | Order terms | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.order_terms_response import OrderTermsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OrderTermsResponse from a JSON string
order_terms_response_instance = OrderTermsResponse.from_json(json)
# print the JSON string representation of the object
print(OrderTermsResponse.to_json())

# convert the object into a dict
order_terms_response_dict = order_terms_response_instance.to_dict()
# create an instance of OrderTermsResponse from a dict
order_terms_response_from_dict = OrderTermsResponse.from_dict(order_terms_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


