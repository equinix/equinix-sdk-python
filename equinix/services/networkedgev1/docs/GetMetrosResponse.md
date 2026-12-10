# GetMetrosResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[MetroResponse]**](MetroResponse.md) | Array of available metros | 

## Example

```python
from equinix.services.networkedgev1.models.get_metros_response import GetMetrosResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetMetrosResponse from a JSON string
get_metros_response_instance = GetMetrosResponse.from_json(json)
# print the JSON string representation of the object
print(GetMetrosResponse.to_json())

# convert the object into a dict
get_metros_response_dict = get_metros_response_instance.to_dict()
# create an instance of GetMetrosResponse from a dict
get_metros_response_from_dict = GetMetrosResponse.from_dict(get_metros_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


