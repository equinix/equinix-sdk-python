# OrderChangeLog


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
from equinix.services.internetaccessv1.models.order_change_log import OrderChangeLog

# TODO update the JSON string below
json = "{}"
# create an instance of OrderChangeLog from a JSON string
order_change_log_instance = OrderChangeLog.from_json(json)
# print the JSON string representation of the object
print(OrderChangeLog.to_json())

# convert the object into a dict
order_change_log_dict = order_change_log_instance.to_dict()
# create an instance of OrderChangeLog from a dict
order_change_log_from_dict = OrderChangeLog.from_dict(order_change_log_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


