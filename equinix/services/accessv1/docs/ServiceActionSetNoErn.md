# ServiceActionSetNoErn

A service action set without an ERN, as returned in list operations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**updated_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | [optional] 
**action_set_id** | **str** | Uniquely identifies an ActionSet within a Service. | 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 
**approved_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**service_id** | **str** | Fully qualified, universally unique id of a service. Starts with the NamespaceId. Formatted like   \&quot;service:&amp;lt;namespace&amp;gt;/&amp;lt;service&amp;gt;\&quot;. | 
**updated_by** | **str** | A string indicating the principal who last invoked an operation to update the resource. | [optional] 
**action_set** | **List[str]** |  | 
**approved_by** | **str** | A string indicating the principal who invoked an operation to approve the resource. | [optional] 

## Example

```python
from equinix.services.accessv1.models.service_action_set_no_ern import ServiceActionSetNoErn

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceActionSetNoErn from a JSON string
service_action_set_no_ern_instance = ServiceActionSetNoErn.from_json(json)
# print the JSON string representation of the object
print(ServiceActionSetNoErn.to_json())

# convert the object into a dict
service_action_set_no_ern_dict = service_action_set_no_ern_instance.to_dict()
# create an instance of ServiceActionSetNoErn from a dict
service_action_set_no_ern_from_dict = ServiceActionSetNoErn.from_dict(service_action_set_no_ern_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


