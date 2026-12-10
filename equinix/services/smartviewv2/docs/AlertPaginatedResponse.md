# AlertPaginatedResponse

Paginated response containing a list of power alert configurations

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[AlertConfigurationReadModel]**](AlertConfigurationReadModel.md) | Array of power alert configurations | [optional] 
**pagination** | [**AlertPaginatedResponsePagination**](AlertPaginatedResponsePagination.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_paginated_response import AlertPaginatedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AlertPaginatedResponse from a JSON string
alert_paginated_response_instance = AlertPaginatedResponse.from_json(json)
# print the JSON string representation of the object
print(AlertPaginatedResponse.to_json())

# convert the object into a dict
alert_paginated_response_dict = alert_paginated_response_instance.to_dict()
# create an instance of AlertPaginatedResponse from a dict
alert_paginated_response_from_dict = AlertPaginatedResponse.from_dict(alert_paginated_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


