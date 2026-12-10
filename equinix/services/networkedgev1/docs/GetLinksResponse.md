# GetLinksResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[DeviceLinkGroup]**](DeviceLinkGroup.md) | Array of available links | 

## Example

```python
from equinix.services.networkedgev1.models.get_links_response import GetLinksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetLinksResponse from a JSON string
get_links_response_instance = GetLinksResponse.from_json(json)
# print the JSON string representation of the object
print(GetLinksResponse.to_json())

# convert the object into a dict
get_links_response_dict = get_links_response_instance.to_dict()
# create an instance of GetLinksResponse from a dict
get_links_response_from_dict = GetLinksResponse.from_dict(get_links_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


