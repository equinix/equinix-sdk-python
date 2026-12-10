# Grantee

An entity that can be granted an access policy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from equinix.services.accessv1.models.grantee import Grantee

# TODO update the JSON string below
json = "{}"
# create an instance of Grantee from a JSON string
grantee_instance = Grantee.from_json(json)
# print the JSON string representation of the object
print(Grantee.to_json())

# convert the object into a dict
grantee_dict = grantee_instance.to_dict()
# create an instance of Grantee from a dict
grantee_from_dict = Grantee.from_dict(grantee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


