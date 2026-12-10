# LoaCriterion

Search criterion item

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_property** | [**LoaCriterionProperty**](LoaCriterionProperty.md) |  | [optional] 
**operator** | [**LoaCriterionOperator**](LoaCriterionOperator.md) |  | [optional] 
**values** | **List[str]** | Criterion values | [optional] 

## Example

```python
from equinix.services.diloav1.models.loa_criterion import LoaCriterion

# TODO update the JSON string below
json = "{}"
# create an instance of LoaCriterion from a JSON string
loa_criterion_instance = LoaCriterion.from_json(json)
# print the JSON string representation of the object
print(LoaCriterion.to_json())

# convert the object into a dict
loa_criterion_dict = loa_criterion_instance.to_dict()
# create an instance of LoaCriterion from a dict
loa_criterion_from_dict = LoaCriterion.from_dict(loa_criterion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


