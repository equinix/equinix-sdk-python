# Event


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**notification_number** | **str** | Notification reference number. | 
**category** | [**Category**](Category.md) |  | [optional] [default to Category.GENERAL]
**type** | [**Type**](Type.md) |  | 
**product_types** | [**List[ProductType]**](ProductType.md) | Product types associated with the given order notification. | [optional] 
**ibxs** | **List[str]** | IBX(s) associated with the notification. | [optional] 
**created_date_time** | **datetime** | Time when the notification was sent. | [optional] 
**summary** | **str** | Notification summary. | 
**status** | [**Status**](Status.md) |  | [optional] 
**contacts** | [**List[NotificationContact]**](NotificationContact.md) | Notification recipient list, if any. | [optional] 
**additional_info** | [**List[AdditionalInfo]**](AdditionalInfo.md) | Additional info, if any. Available fields: SUPPORT_PLAN_PERCENTAGE, ACCOUNT_NAME, ACCOUNT_NUMBER, START_DATETIME, END_DATETIME, PRIORITY, IS_GLOBAL_NOTIFICATION | [optional] 

## Example

```python
from equinix.services.unifiednotificationv2.models.event import Event

# TODO update the JSON string below
json = "{}"
# create an instance of Event from a JSON string
event_instance = Event.from_json(json)
# print the JSON string representation of the object
print(Event.to_json())

# convert the object into a dict
event_dict = event_instance.to_dict()
# create an instance of Event from a dict
event_from_dict = Event.from_dict(event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


