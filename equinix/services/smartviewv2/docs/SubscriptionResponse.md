# SubscriptionResponse

Subscription Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**status** | [**SubscriptionResponseStatus**](SubscriptionResponseStatus.md) |  | [optional] 
**message_type** | [**MessageType**](MessageType.md) |  | [optional] 
**channel** | [**Channel**](Channel.md) |  | [optional] 
**org_id** | **str** |  | [optional] 
**created_by** | **str** |  | [optional] 
**created_date_time** | **datetime** |  | [optional] 
**updated_by** | **str** |  | [optional] 
**updated_date_time** | **datetime** |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.subscription_response import SubscriptionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionResponse from a JSON string
subscription_response_instance = SubscriptionResponse.from_json(json)
# print the JSON string representation of the object
print(SubscriptionResponse.to_json())

# convert the object into a dict
subscription_response_dict = subscription_response_instance.to_dict()
# create an instance of SubscriptionResponse from a dict
subscription_response_from_dict = SubscriptionResponse.from_dict(subscription_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


