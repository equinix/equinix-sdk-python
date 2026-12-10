# Cabinet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**space_id** | **str** |  | 
**number** | **str** |  | 
**patch_panels_count** | **int** |  | 
**cage** | [**CageRef**](CageRef.md) |  | 
**location** | [**Location**](Location.md) |  | 
**account** | [**SecureCageAccount**](SecureCageAccount.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.cabinet import Cabinet

# TODO update the JSON string below
json = "{}"
# create an instance of Cabinet from a JSON string
cabinet_instance = Cabinet.from_json(json)
# print the JSON string representation of the object
print(Cabinet.to_json())

# convert the object into a dict
cabinet_dict = cabinet_instance.to_dict()
# create an instance of Cabinet from a dict
cabinet_from_dict = Cabinet.from_dict(cabinet_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


