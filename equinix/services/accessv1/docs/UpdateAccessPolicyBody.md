# UpdateAccessPolicyBody

Request body for updating an access policy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **Dict[str, str]** | Additional user-controlled data about this resource. | 
**description** | **str** |  | [optional] 
**permissions** | [**List[UserRectSetInner]**](UserRectSetInner.md) | A set of permissions, each of which may be an inline permission, a permission set reference,   or a foreign access policy reference. | 
**intersect** | [**List[UserRectSetInner]**](UserRectSetInner.md) | Entries must appear in both the &#x60;intersect&#x60; field and the &#x60;permissions&#x60; to be in the                 results from this permission object. | [optional] 
**subtract** | [**List[InlinePermission]**](InlinePermission.md) | Entries in the &#x60;subtract&#x60; field are not included in the results from this permission                object. | [optional] 
**allow_bad_refs** | [**UpdateAccessPolicyBodyAllowBadRefs**](UpdateAccessPolicyBodyAllowBadRefs.md) |  | [optional] 
**last_rev** | **str** | An opaque string that represents the expected revision of a given resource. This is provided when a resource is   updated so that if a concurrent update has occurred since the resource was read, then the collision will be detected. | 

## Example

```python
from equinix.services.accessv1.models.update_access_policy_body import UpdateAccessPolicyBody

# TODO update the JSON string below
json = "{}"
# create an instance of UpdateAccessPolicyBody from a JSON string
update_access_policy_body_instance = UpdateAccessPolicyBody.from_json(json)
# print the JSON string representation of the object
print(UpdateAccessPolicyBody.to_json())

# convert the object into a dict
update_access_policy_body_dict = update_access_policy_body_instance.to_dict()
# create an instance of UpdateAccessPolicyBody from a dict
update_access_policy_body_from_dict = UpdateAccessPolicyBody.from_dict(update_access_policy_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


