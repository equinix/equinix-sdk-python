# ProjectV2PaginatedResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**ProjectV2PaginatedResponsePagination**](ProjectV2PaginatedResponsePagination.md) |  | [optional] 
**data** | [**List[ProjectV2Response]**](ProjectV2Response.md) |  | [optional] 

## Example

```python
from equinix.services.getprojectsv2.models.project_v2_paginated_response import ProjectV2PaginatedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ProjectV2PaginatedResponse from a JSON string
project_v2_paginated_response_instance = ProjectV2PaginatedResponse.from_json(json)
# print the JSON string representation of the object
print(ProjectV2PaginatedResponse.to_json())

# convert the object into a dict
project_v2_paginated_response_dict = project_v2_paginated_response_instance.to_dict()
# create an instance of ProjectV2PaginatedResponse from a dict
project_v2_paginated_response_from_dict = ProjectV2PaginatedResponse.from_dict(project_v2_paginated_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


