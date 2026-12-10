# PaginatedResponseAlertReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[AlertReadModel]**](AlertReadModel.md) | Array of the alerts. | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.paginated_response_alert_read_model import PaginatedResponseAlertReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResponseAlertReadModel from a JSON string
paginated_response_alert_read_model_instance = PaginatedResponseAlertReadModel.from_json(json)
# print the JSON string representation of the object
print(PaginatedResponseAlertReadModel.to_json())

# convert the object into a dict
paginated_response_alert_read_model_dict = paginated_response_alert_read_model_instance.to_dict()
# create an instance of PaginatedResponseAlertReadModel from a dict
paginated_response_alert_read_model_from_dict = PaginatedResponseAlertReadModel.from_dict(paginated_response_alert_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


