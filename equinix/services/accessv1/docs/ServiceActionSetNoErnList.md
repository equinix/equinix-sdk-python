# ServiceActionSetNoErnList

A paginated list of service action sets (without ERNs).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list** | [**List[ServiceActionSetNoErn]**](ServiceActionSetNoErn.md) |  | 
**next_page_token** | **str** | When paging through results, the NextPageToken indicates what page to read next. It is obtained from the previous   call. | [optional] 

## Example

```python
from equinix.services.accessv1.models.service_action_set_no_ern_list import ServiceActionSetNoErnList

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceActionSetNoErnList from a JSON string
service_action_set_no_ern_list_instance = ServiceActionSetNoErnList.from_json(json)
# print the JSON string representation of the object
print(ServiceActionSetNoErnList.to_json())

# convert the object into a dict
service_action_set_no_ern_list_dict = service_action_set_no_ern_list_instance.to_dict()
# create an instance of ServiceActionSetNoErnList from a dict
service_action_set_no_ern_list_from_dict = ServiceActionSetNoErnList.from_dict(service_action_set_no_ern_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


