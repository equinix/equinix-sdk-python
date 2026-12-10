# IbxLocationCagesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cage** | **str** |  | 
**account_number** | **str** |  | 
**cabinets** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.ibx_location_cages_inner import IbxLocationCagesInner

# TODO update the JSON string below
json = "{}"
# create an instance of IbxLocationCagesInner from a JSON string
ibx_location_cages_inner_instance = IbxLocationCagesInner.from_json(json)
# print the JSON string representation of the object
print(IbxLocationCagesInner.to_json())

# convert the object into a dict
ibx_location_cages_inner_dict = ibx_location_cages_inner_instance.to_dict()
# create an instance of IbxLocationCagesInner from a dict
ibx_location_cages_inner_from_dict = IbxLocationCagesInner.from_dict(ibx_location_cages_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


