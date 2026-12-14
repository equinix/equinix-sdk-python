# IpBlockIpv6Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** |  | [optional] 
**addressing_plans** | [**List[IpBlockAddressingPlans]**](IpBlockAddressingPlans.md) | Collection of addressing plans  | [optional] 
**questions** | [**List[IpBlockQuestions]**](IpBlockQuestions.md) | Connection of questions  | [optional] 
**prefix_length** | **int** | Length of the IP block, number after the / (slash)  | 

## Example

```python
from equinix.services.internetaccessv1.models.ip_block_ipv6_request import IpBlockIpv6Request

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockIpv6Request from a JSON string
ip_block_ipv6_request_instance = IpBlockIpv6Request.from_json(json)
# print the JSON string representation of the object
print(IpBlockIpv6Request.to_json())

# convert the object into a dict
ip_block_ipv6_request_dict = ip_block_ipv6_request_instance.to_dict()
# create an instance of IpBlockIpv6Request from a dict
ip_block_ipv6_request_from_dict = IpBlockIpv6Request.from_dict(ip_block_ipv6_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


