# PageResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **List[object]** |  | [optional] 
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.page_response import PageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PageResponse from a JSON string
page_response_instance = PageResponse.from_json(json)
# print the JSON string representation of the object
print(PageResponse.to_json())

# convert the object into a dict
page_response_dict = page_response_instance.to_dict()
# create an instance of PageResponse from a dict
page_response_from_dict = PageResponse.from_dict(page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


