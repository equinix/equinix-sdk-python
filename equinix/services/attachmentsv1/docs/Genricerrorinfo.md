# Genricerrorinfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**errors** | [**List[Genricerrortype]**](Genricerrortype.md) |  | [optional] 
**ticket_id** | **str** |  | [optional] 

## Example

```python
from equinix.services.attachmentsv1.models.genricerrorinfo import Genricerrorinfo

# TODO update the JSON string below
json = "{}"
# create an instance of Genricerrorinfo from a JSON string
genricerrorinfo_instance = Genricerrorinfo.from_json(json)
# print the JSON string representation of the object
print(Genricerrorinfo.to_json())

# convert the object into a dict
genricerrorinfo_dict = genricerrorinfo_instance.to_dict()
# create an instance of Genricerrorinfo from a dict
genricerrorinfo_from_dict = Genricerrorinfo.from_dict(genricerrorinfo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


