# IpBlockIpv4Request


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** |  | [optional] 
**addressing_plans** | [**List[IpBlockAddressingPlans]**](IpBlockAddressingPlans.md) | Collection of addressing plans  | [optional] 
**questions** | [**List[IpBlockQuestions]**](IpBlockQuestions.md) | Connection of questions  | [optional] 
**prefix_length** | **int** | Length of the IP block, number after the / (slash) | 

## Example

```python
from equinix.services.internetaccessv1.models.ip_block_ipv4_request import IpBlockIpv4Request

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockIpv4Request from a JSON string
ip_block_ipv4_request_instance = IpBlockIpv4Request.from_json(json)
# print the JSON string representation of the object
print(IpBlockIpv4Request.to_json())

# convert the object into a dict
ip_block_ipv4_request_dict = ip_block_ipv4_request_instance.to_dict()
# create an instance of IpBlockIpv4Request from a dict
ip_block_ipv4_request_from_dict = IpBlockIpv4Request.from_dict(ip_block_ipv4_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


