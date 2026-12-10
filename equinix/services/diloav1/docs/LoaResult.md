# LoaResult

Digital LOA change result

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**State**](State.md) |  | [optional] 

## Example

```python
from equinix.services.diloav1.models.loa_result import LoaResult

# TODO update the JSON string below
json = "{}"
# create an instance of LoaResult from a JSON string
loa_result_instance = LoaResult.from_json(json)
# print the JSON string representation of the object
print(LoaResult.to_json())

# convert the object into a dict
loa_result_dict = loa_result_instance.to_dict()
# create an instance of LoaResult from a dict
loa_result_from_dict = LoaResult.from_dict(loa_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


