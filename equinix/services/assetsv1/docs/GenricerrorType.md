# GenricerrorType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**fields** | **List[str]** |  | [optional] 
**message** | **str** |  | [optional] 

## Example

```python
from equinix.services.assetsv1.models.genricerror_type import GenricerrorType

# TODO update the JSON string below
json = "{}"
# create an instance of GenricerrorType from a JSON string
genricerror_type_instance = GenricerrorType.from_json(json)
# print the JSON string representation of the object
print(GenricerrorType.to_json())

# convert the object into a dict
genricerror_type_dict = genricerror_type_instance.to_dict()
# create an instance of GenricerrorType from a dict
genricerror_type_from_dict = GenricerrorType.from_dict(genricerror_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


