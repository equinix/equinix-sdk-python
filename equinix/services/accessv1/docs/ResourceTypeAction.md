# ResourceTypeAction

A named action defined on a resource type within a service.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | [optional] 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**resource_type** | **str** | Identifies a resource type within a service, formatted as \&quot;resourcetype:&lt;typeName&gt;\&quot;. | [optional] 
**resource_type_ern** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
**action** | **str** | Id of an action, unique across all aspects of its service | 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 

## Example

```python
from equinix.services.accessv1.models.resource_type_action import ResourceTypeAction

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceTypeAction from a JSON string
resource_type_action_instance = ResourceTypeAction.from_json(json)
# print the JSON string representation of the object
print(ResourceTypeAction.to_json())

# convert the object into a dict
resource_type_action_dict = resource_type_action_instance.to_dict()
# create an instance of ResourceTypeAction from a dict
resource_type_action_from_dict = ResourceTypeAction.from_dict(resource_type_action_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


