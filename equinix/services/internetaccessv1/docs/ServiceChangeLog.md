# ServiceChangeLog


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_by** | **str** |  | 
**created_by_full_name** | **str** |  | 
**created_by_email** | **str** |  | 
**created_date_time** | **datetime** |  | 
**updated_by** | **str** |  | 
**updated_by_full_name** | **str** |  | 
**updated_by_email** | **str** |  | 
**updated_date_time** | **datetime** |  | 
**deleted_by** | **str** |  | [optional] 
**deleted_by_full_name** | **str** |  | [optional] 
**deleted_by_email** | **str** |  | [optional] 
**deleted_date_time** | **datetime** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_change_log import ServiceChangeLog

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceChangeLog from a JSON string
service_change_log_instance = ServiceChangeLog.from_json(json)
# print the JSON string representation of the object
print(ServiceChangeLog.to_json())

# convert the object into a dict
service_change_log_dict = service_change_log_instance.to_dict()
# create an instance of ServiceChangeLog from a dict
service_change_log_from_dict = ServiceChangeLog.from_dict(service_change_log_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


