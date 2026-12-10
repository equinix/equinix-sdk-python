# PageDetailsForResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**size** | **int** | Page Size | [optional] 
**total_elements** | **float** | Total number of records | [optional] 
**total_pages** | **int** | Total number of pages | [optional] 
**number** | **int** | Current page number | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.page_details_for_response import PageDetailsForResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PageDetailsForResponse from a JSON string
page_details_for_response_instance = PageDetailsForResponse.from_json(json)
# print the JSON string representation of the object
print(PageDetailsForResponse.to_json())

# convert the object into a dict
page_details_for_response_dict = page_details_for_response_instance.to_dict()
# create an instance of PageDetailsForResponse from a dict
page_details_for_response_from_dict = PageDetailsForResponse.from_dict(page_details_for_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


