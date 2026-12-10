# AndQuery


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_property** | **str** |  | 
**operator** | [**SimpleExpressionOperator**](SimpleExpressionOperator.md) |  | 
**values** | **List[str]** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.and_query import AndQuery

# TODO update the JSON string below
json = "{}"
# create an instance of AndQuery from a JSON string
and_query_instance = AndQuery.from_json(json)
# print the JSON string representation of the object
print(AndQuery.to_json())

# convert the object into a dict
and_query_dict = and_query_instance.to_dict()
# create an instance of AndQuery from a dict
and_query_from_dict = AndQuery.from_dict(and_query_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


