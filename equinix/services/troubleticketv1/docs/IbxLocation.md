# IbxLocation

IBX, Cage, Accounts and Cabinet  information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** |  | 
**cages** | [**List[IbxLocationCagesInner]**](IbxLocationCagesInner.md) |  | 

## Example

```python
from equinix.services.troubleticketv1.models.ibx_location import IbxLocation

# TODO update the JSON string below
json = "{}"
# create an instance of IbxLocation from a JSON string
ibx_location_instance = IbxLocation.from_json(json)
# print the JSON string representation of the object
print(IbxLocation.to_json())

# convert the object into a dict
ibx_location_dict = ibx_location_instance.to_dict()
# create an instance of IbxLocation from a dict
ibx_location_from_dict = IbxLocation.from_dict(ibx_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


