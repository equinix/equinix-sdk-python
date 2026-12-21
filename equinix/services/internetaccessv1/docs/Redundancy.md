# Redundancy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | defines if redundancy is enabled. | 
**priority** | [**RedundancyPriority**](RedundancyPriority.md) |  | 
**group** | **UUID** | Group identifier | 

## Example

```python
from equinix.services.internetaccessv1.models.redundancy import Redundancy

# TODO update the JSON string below
json = "{}"
# create an instance of Redundancy from a JSON string
redundancy_instance = Redundancy.from_json(json)
# print the JSON string representation of the object
print(Redundancy.to_json())

# convert the object into a dict
redundancy_dict = redundancy_instance.to_dict()
# create an instance of Redundancy from a dict
redundancy_from_dict = Redundancy.from_dict(redundancy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


