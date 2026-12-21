# PortReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Port URI | 
**type** | [**PortReadModelType**](PortReadModelType.md) |  | 
**uuid** | **UUID** | Port identifier | 

## Example

```python
from equinix.services.internetaccessv1.models.port_read_model import PortReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of PortReadModel from a JSON string
port_read_model_instance = PortReadModel.from_json(json)
# print the JSON string representation of the object
print(PortReadModel.to_json())

# convert the object into a dict
port_read_model_dict = port_read_model_instance.to_dict()
# create an instance of PortReadModel from a dict
port_read_model_from_dict = PortReadModel.from_dict(port_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


