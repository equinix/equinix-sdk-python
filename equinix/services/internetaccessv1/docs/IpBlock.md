# IpBlock


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** |  | [optional] 
**addressing_plans** | [**List[IpBlockAddressingPlans]**](IpBlockAddressingPlans.md) | Collection of addressing plans  | [optional] 
**questions** | [**List[IpBlockQuestions]**](IpBlockQuestions.md) | Connection of questions  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.ip_block import IpBlock

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlock from a JSON string
ip_block_instance = IpBlock.from_json(json)
# print the JSON string representation of the object
print(IpBlock.to_json())

# convert the object into a dict
ip_block_dict = ip_block_instance.to_dict()
# create an instance of IpBlock from a dict
ip_block_from_dict = IpBlock.from_dict(ip_block_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


