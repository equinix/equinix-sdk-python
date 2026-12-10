# CustomerRoute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ip_block** | [**CustomerIpBlock**](CustomerIpBlock.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route import CustomerRoute

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRoute from a JSON string
customer_route_instance = CustomerRoute.from_json(json)
# print the JSON string representation of the object
print(CustomerRoute.to_json())

# convert the object into a dict
customer_route_dict = customer_route_instance.to_dict()
# create an instance of CustomerRoute from a dict
customer_route_from_dict = CustomerRoute.from_dict(customer_route_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


