# DowntimeNotification

Details of a downtime notification

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**notification_type** | [**DowntimeNotificationNotificationType**](DowntimeNotificationNotificationType.md) |  | [optional] 
**start_date_time** | **datetime** | Start of the downtime. | [optional] 
**end_date_time** | **datetime** | End of the downtime. | [optional] 
**impacted_services** | [**List[ImpactedServices]**](ImpactedServices.md) | An array of services impacted by the downtime. | [optional] 
**additional_message** | **str** | Any additional messages. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.downtime_notification import DowntimeNotification

# TODO update the JSON string below
json = "{}"
# create an instance of DowntimeNotification from a JSON string
downtime_notification_instance = DowntimeNotification.from_json(json)
# print the JSON string representation of the object
print(DowntimeNotification.to_json())

# convert the object into a dict
downtime_notification_dict = downtime_notification_instance.to_dict()
# create an instance of DowntimeNotification from a dict
downtime_notification_from_dict = DowntimeNotification.from_dict(downtime_notification_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


