# IpBlockReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Ip block URI | [optional] 
**uuid** | **UUID** |  | [optional] 
**type** | [**IpBlockReadModelType**](IpBlockReadModelType.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.ip_block_read_model import IpBlockReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockReadModel from a JSON string
ip_block_read_model_instance = IpBlockReadModel.from_json(json)
# print the JSON string representation of the object
print(IpBlockReadModel.to_json())

# convert the object into a dict
ip_block_read_model_dict = ip_block_read_model_instance.to_dict()
# create an instance of IpBlockReadModel from a dict
ip_block_read_model_from_dict = IpBlockReadModel.from_dict(ip_block_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


