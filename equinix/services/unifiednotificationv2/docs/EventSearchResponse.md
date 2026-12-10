# EventSearchResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Event]**](Event.md) | POST Event Search | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 

## Example

```python
from equinix.services.unifiednotificationv2.models.event_search_response import EventSearchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EventSearchResponse from a JSON string
event_search_response_instance = EventSearchResponse.from_json(json)
# print the JSON string representation of the object
print(EventSearchResponse.to_json())

# convert the object into a dict
event_search_response_dict = event_search_response_instance.to_dict()
# create an instance of EventSearchResponse from a dict
event_search_response_from_dict = EventSearchResponse.from_dict(event_search_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


