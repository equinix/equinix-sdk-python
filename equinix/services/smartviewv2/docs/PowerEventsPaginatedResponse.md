# PowerEventsPaginatedResponse

Paginated response containing a list of power events

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[PowerEventReadModel]**](PowerEventReadModel.md) | Array of power events | [optional] 
**limit** | **int** | Number of records returned per request | [optional] 
**offset** | **int** | Starting record index for this page | [optional] 
**total_count** | **int** | Total number of records matching the query | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_events_paginated_response import PowerEventsPaginatedResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PowerEventsPaginatedResponse from a JSON string
power_events_paginated_response_instance = PowerEventsPaginatedResponse.from_json(json)
# print the JSON string representation of the object
print(PowerEventsPaginatedResponse.to_json())

# convert the object into a dict
power_events_paginated_response_dict = power_events_paginated_response_instance.to_dict()
# create an instance of PowerEventsPaginatedResponse from a dict
power_events_paginated_response_from_dict = PowerEventsPaginatedResponse.from_dict(power_events_paginated_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


