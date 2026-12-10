# ResourceType

A resource type definition registered within a project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**updated_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**created_by** | **str** | A string indicating the principal who invoked an operation to create the resource. | [optional] 
**created_at** | **str** | A string timestamp indicating when the resource was created. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**resource_type** | **str** | Identifies a resource type within a service, formatted as \&quot;resourcetype:&lt;typeName&gt;\&quot;. | 
**rev** | **str** | An opaque string that represents the revision of a given resource. Each time the resource is updated, this value   changes. | 
**approved_at** | **str** | A string timestamp indicating when the resource was last updated. Formatted like: \&quot;2025-02-12T17:24:19.033772087Z\&quot; | [optional] 
**ern** | **str** | Equinix resource name, a universally unique identifier for a resource across all clouds, regions, and   services. Formatted as   \&quot;ern:&amp;lt;cloudId&amp;gt;:&amp;lt;serviceId&amp;gt;:&amp;lt;regionId&amp;gt;:&amp;lt;projectId&amp;gt;:&amp;lt;resourceType&amp;gt;:&amp;lt;resourceId&amp;gt;\&quot;. | 
**updated_by** | **str** | A string indicating the principal who last invoked an operation to update the resource. | [optional] 
**attributes** | [**AttributeSet**](AttributeSet.md) | Identify the attributes which are included on this resource                                          type. | [optional] 
**approved_by** | **str** | A string indicating the principal who invoked an operation to approve the resource. | [optional] 

## Example

```python
from equinix.services.accessv1.models.resource_type import ResourceType

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceType from a JSON string
resource_type_instance = ResourceType.from_json(json)
# print the JSON string representation of the object
print(ResourceType.to_json())

# convert the object into a dict
resource_type_dict = resource_type_instance.to_dict()
# create an instance of ResourceType from a dict
resource_type_from_dict = ResourceType.from_dict(resource_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


