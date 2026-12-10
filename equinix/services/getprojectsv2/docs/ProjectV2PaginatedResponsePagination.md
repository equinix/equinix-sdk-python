# ProjectV2PaginatedResponsePagination


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | the data items would be fetched from the user input offset point | [optional] 
**limit** | **int** | max number of data items that can be fetched in current request | [optional] [default to 20]
**total** | **int** | total number of data items available | [optional] 
**previous** | **object** |  | [optional] 
**next** | **object** |  | [optional] 

## Example

```python
from equinix.services.getprojectsv2.models.project_v2_paginated_response_pagination import ProjectV2PaginatedResponsePagination

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectV2PaginatedResponsePagination from a JSON string
project_v2_paginated_response_pagination_instance = ProjectV2PaginatedResponsePagination.from_json(json)
# print the JSON string representation of the object
print(ProjectV2PaginatedResponsePagination.to_json())

# convert the object into a dict
project_v2_paginated_response_pagination_dict = project_v2_paginated_response_pagination_instance.to_dict()
# create an instance of ProjectV2PaginatedResponsePagination from a dict
project_v2_paginated_response_pagination_from_dict = ProjectV2PaginatedResponsePagination.from_dict(project_v2_paginated_response_pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


