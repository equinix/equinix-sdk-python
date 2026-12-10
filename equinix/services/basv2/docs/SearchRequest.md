# SearchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx_code** | **str** | IBX where billing account can place order. | [optional] 
**metro_code** | **str** | Metro where billing account can place order. | [optional] 
**account_status** | [**List[AccountStatus]**](AccountStatus.md) | List of account status to search. | [optional] 
**project_id** | **str** | Project id where billing account associated with. | [optional] 
**limit** | **int** | Specifies the page size. | [optional] [default to 100]
**offset** | **int** | Specifies where to start a page. It is the starting point of the collection returned from the server. | [optional] [default to 0]

## Example

```python
from equinix.services.basv2.models.search_request import SearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SearchRequest from a JSON string
search_request_instance = SearchRequest.from_json(json)
# print the JSON string representation of the object
print(SearchRequest.to_json())

# convert the object into a dict
search_request_dict = search_request_instance.to_dict()
# create an instance of SearchRequest from a dict
search_request_from_dict = SearchRequest.from_dict(search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


