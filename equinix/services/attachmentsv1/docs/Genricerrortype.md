# Genricerrortype


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from equinix.services.attachmentsv1.models.genricerrortype import Genricerrortype

# TODO update the JSON string below
json = "{}"
# create an instance of Genricerrortype from a JSON string
genricerrortype_instance = Genricerrortype.from_json(json)
# print the JSON string representation of the object
print(Genricerrortype.to_json())

# convert the object into a dict
genricerrortype_dict = genricerrortype_instance.to_dict()
# create an instance of Genricerrortype from a dict
genricerrortype_from_dict = Genricerrortype.from_dict(genricerrortype_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


