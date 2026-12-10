# SubscriptionData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alarm_message_data** | [**List[AlarmMessageData]**](AlarmMessageData.md) | alarm message data | [optional] 
**alert_message_data** | [**List[AlertMessageData]**](AlertMessageData.md) | alert message data | [optional] 
**environment_message_data** | [**List[EnvironmentMessageData]**](EnvironmentMessageData.md) | environment message data | [optional] 
**metered_power_message_data** | [**List[MeteredPowerMessageData]**](MeteredPowerMessageData.md) | metered-power message data | [optional] 
**power_message_data** | [**List[PowerMessageData]**](PowerMessageData.md) | power message data | [optional] 
**tag_point_message_data** | [**List[TagPointMessageData]**](TagPointMessageData.md) | tag-point message data | [optional] 
**pagination** | [**Pagination**](Pagination.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.subscription_data import SubscriptionData

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionData from a JSON string
subscription_data_instance = SubscriptionData.from_json(json)
# print the JSON string representation of the object
print(SubscriptionData.to_json())

# convert the object into a dict
subscription_data_dict = subscription_data_instance.to_dict()
# create an instance of SubscriptionData from a dict
subscription_data_from_dict = SubscriptionData.from_dict(subscription_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


