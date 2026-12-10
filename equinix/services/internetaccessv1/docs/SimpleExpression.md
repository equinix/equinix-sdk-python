# SimpleExpression


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_property** | **str** |  | 
**operator** | [**SimpleExpressionOperator**](SimpleExpressionOperator.md) |  | 
**values** | **List[str]** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.simple_expression import SimpleExpression

# TODO update the JSON string below
json = "{}"
# create an instance of SimpleExpression from a JSON string
simple_expression_instance = SimpleExpression.from_json(json)
# print the JSON string representation of the object
print(SimpleExpression.to_json())

# convert the object into a dict
simple_expression_dict = simple_expression_instance.to_dict()
# create an instance of SimpleExpression from a dict
simple_expression_from_dict = SimpleExpression.from_dict(simple_expression_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


