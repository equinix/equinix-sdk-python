# UniqueEntityReference


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** |  | 
**uuid** | **UUID** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.unique_entity_reference import UniqueEntityReference

# TODO update the JSON string below
json = "{}"
# create an instance of UniqueEntityReference from a JSON string
unique_entity_reference_instance = UniqueEntityReference.from_json(json)
# print the JSON string representation of the object
print(UniqueEntityReference.to_json())

# convert the object into a dict
unique_entity_reference_dict = unique_entity_reference_instance.to_dict()
# create an instance of UniqueEntityReference from a dict
unique_entity_reference_from_dict = UniqueEntityReference.from_dict(unique_entity_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


