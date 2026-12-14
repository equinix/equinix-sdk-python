# IpBlockReadModelIpv4


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Ip block URI | [optional] 
**uuid** | **UUID** |  | [optional] 
**type** | [**IpBlockReadModelType**](IpBlockReadModelType.md) |  | 
**prefix** | **str** | Subnet prefix | [optional] 
**prefix_length** | **int** | Determines the size of ip subnet | [optional] 
**addressing_plans** | [**List[IpBlockAddressingPlans]**](IpBlockAddressingPlans.md) | Collection of addressing plans | [optional] 
**questions** | [**List[IpBlockQuestions]**](IpBlockQuestions.md) | Connection of questions | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.ip_block_read_model_ipv4 import IpBlockReadModelIpv4

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockReadModelIpv4 from a JSON string
ip_block_read_model_ipv4_instance = IpBlockReadModelIpv4.from_json(json)
# print the JSON string representation of the object
print(IpBlockReadModelIpv4.to_json())

# convert the object into a dict
ip_block_read_model_ipv4_dict = ip_block_read_model_ipv4_instance.to_dict()
# create an instance of IpBlockReadModelIpv4 from a dict
ip_block_read_model_ipv4_from_dict = IpBlockReadModelIpv4.from_dict(ip_block_read_model_ipv4_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


