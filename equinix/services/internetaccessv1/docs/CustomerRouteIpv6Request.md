# CustomerRouteIpv6Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ip_block** | [**IpBlockIpv6Request**](IpBlockIpv6Request.md) |  | [optional] 
**prefix** | **str** | Subnet prefix  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route_ipv6_request import CustomerRouteIpv6Request

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRouteIpv6Request from a JSON string
customer_route_ipv6_request_instance = CustomerRouteIpv6Request.from_json(json)
# print the JSON string representation of the object
print(CustomerRouteIpv6Request.to_json())

# convert the object into a dict
customer_route_ipv6_request_dict = customer_route_ipv6_request_instance.to_dict()
# create an instance of CustomerRouteIpv6Request from a dict
customer_route_ipv6_request_from_dict = CustomerRouteIpv6Request.from_dict(customer_route_ipv6_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


