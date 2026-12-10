# IpBlockAddressingPlans


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**size** | **int** |  | 
**purpose** | [**PurposeOfIpBlock**](PurposeOfIpBlock.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.ip_block_addressing_plans import IpBlockAddressingPlans

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockAddressingPlans from a JSON string
ip_block_addressing_plans_instance = IpBlockAddressingPlans.from_json(json)
# print the JSON string representation of the object
print(IpBlockAddressingPlans.to_json())

# convert the object into a dict
ip_block_addressing_plans_dict = ip_block_addressing_plans_instance.to_dict()
# create an instance of IpBlockAddressingPlans from a dict
ip_block_addressing_plans_from_dict = IpBlockAddressingPlans.from_dict(ip_block_addressing_plans_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


