# LastRevBody

Request body for operations that only require a last-known resource revision.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_rev** | **str** | An opaque string that represents the expected revision of a given resource. This is provided when a resource is   updated so that if a concurrent update has occurred since the resource was read, then the collision will be detected. | 

## Example

```python
from equinix.services.accessv1.models.last_rev_body import LastRevBody

# TODO update the JSON string below
json = "{}"
# create an instance of LastRevBody from a JSON string
last_rev_body_instance = LastRevBody.from_json(json)
# print the JSON string representation of the object
print(LastRevBody.to_json())

# convert the object into a dict
last_rev_body_dict = last_rev_body_instance.to_dict()
# create an instance of LastRevBody from a dict
last_rev_body_from_dict = LastRevBody.from_dict(last_rev_body_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


