# ServiceActions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **str** | Fully qualified, universally unique id of a service. Starts with the NamespaceId. Formatted like   \&quot;service:&amp;lt;namespace&amp;gt;/&amp;lt;service&amp;gt;\&quot;. | 
**actions** | [**List[ServiceActionsActionsInner]**](ServiceActionsActionsInner.md) |  | 

## Example

```python
from equinix.services.accessv1.models.service_actions import ServiceActions

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceActions from a JSON string
service_actions_instance = ServiceActions.from_json(json)
# print the JSON string representation of the object
print(ServiceActions.to_json())

# convert the object into a dict
service_actions_dict = service_actions_instance.to_dict()
# create an instance of ServiceActions from a dict
service_actions_from_dict = ServiceActions.from_dict(service_actions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


