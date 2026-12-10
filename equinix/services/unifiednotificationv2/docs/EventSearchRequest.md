# EventSearchRequest

Event search request object containing filter, sort and pagination criteria.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | [**Filter**](Filter.md) |  | [optional] 
**sort** | [**List[SortCriteria]**](SortCriteria.md) |  | [optional] 
**pagination** | [**PaginationRequest**](PaginationRequest.md) |  | [optional] 

## Example

```python
from equinix.services.unifiednotificationv2.models.event_search_request import EventSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EventSearchRequest from a JSON string
event_search_request_instance = EventSearchRequest.from_json(json)
# print the JSON string representation of the object
print(EventSearchRequest.to_json())

# convert the object into a dict
event_search_request_dict = event_search_request_instance.to_dict()
# create an instance of EventSearchRequest from a dict
event_search_request_from_dict = EventSearchRequest.from_dict(event_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


