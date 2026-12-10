# AlertPaginatedResponsePagination

Pagination metadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**offset** | **int** | Starting record index for this page | [optional] 
**limit** | **int** | Number of records returned per request | [optional] 
**total** | **int** | Total number of records matching the query | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_paginated_response_pagination import AlertPaginatedResponsePagination

# TODO update the JSON string below
json = "{}"
# create an instance of AlertPaginatedResponsePagination from a JSON string
alert_paginated_response_pagination_instance = AlertPaginatedResponsePagination.from_json(json)
# print the JSON string representation of the object
print(AlertPaginatedResponsePagination.to_json())

# convert the object into a dict
alert_paginated_response_pagination_dict = alert_paginated_response_pagination_instance.to_dict()
# create an instance of AlertPaginatedResponsePagination from a dict
alert_paginated_response_pagination_from_dict = AlertPaginatedResponsePagination.from_dict(alert_paginated_response_pagination_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


