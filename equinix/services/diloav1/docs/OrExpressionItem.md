# OrExpressionItem

AND or OR expression type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_or** | [**List[LoaCriterion]**](LoaCriterion.md) | Search criterion item displaying a record if any of the conditions separated by &#39;or&#39; is true | [optional] 
**var_property** | [**LoaCriterionProperty**](LoaCriterionProperty.md) |  | [optional] 
**operator** | [**LoaCriterionOperator**](LoaCriterionOperator.md) |  | [optional] 
**values** | **List[str]** | Criterion values | [optional] 

## Example

```python
from equinix.services.diloav1.models.or_expression_item import OrExpressionItem

# TODO update the JSON string below
json = "{}"
# create an instance of OrExpressionItem from a JSON string
or_expression_item_instance = OrExpressionItem.from_json(json)
# print the JSON string representation of the object
print(OrExpressionItem.to_json())

# convert the object into a dict
or_expression_item_dict = or_expression_item_instance.to_dict()
# create an instance of OrExpressionItem from a dict
or_expression_item_from_dict = OrExpressionItem.from_dict(or_expression_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


