# AddGrantBody

Request body for adding a grant to an access policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grantee** | [**Grantee**](Grantee.md) |  | 
**last_rev** | **str** | An opaque string that represents the expected revision of a given resource. This is provided when a resource is   updated so that if a concurrent update has occurred since the resource was read, then the collision will be detected. | [optional] 

## Example

```python
from equinix.services.accessv1.models.add_grant_body import AddGrantBody

# TODO update the JSON string below
json = "{}"
# create an instance of AddGrantBody from a JSON string
add_grant_body_instance = AddGrantBody.from_json(json)
# print the JSON string representation of the object
print(AddGrantBody.to_json())

# convert the object into a dict
add_grant_body_dict = add_grant_body_instance.to_dict()
# create an instance of AddGrantBody from a dict
add_grant_body_from_dict = AddGrantBody.from_dict(add_grant_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


