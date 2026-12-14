# IpBlockReadModelIpv6


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Ip block URI | [optional] 
**uuid** | **UUID** |  | [optional] 
**type** | [**IpBlockReadModelType**](IpBlockReadModelType.md) |  | 
**prefix** | **str** | Subnet prefix | [optional] 
**prefix_length** | **int** | Determines the size of ip subnet | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.ip_block_read_model_ipv6 import IpBlockReadModelIpv6

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockReadModelIpv6 from a JSON string
ip_block_read_model_ipv6_instance = IpBlockReadModelIpv6.from_json(json)
# print the JSON string representation of the object
print(IpBlockReadModelIpv6.to_json())

# convert the object into a dict
ip_block_read_model_ipv6_dict = ip_block_read_model_ipv6_instance.to_dict()
# create an instance of IpBlockReadModelIpv6 from a dict
ip_block_read_model_ipv6_from_dict = IpBlockReadModelIpv6.from_dict(ip_block_read_model_ipv6_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


