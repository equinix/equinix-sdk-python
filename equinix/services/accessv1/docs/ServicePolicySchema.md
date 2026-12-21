# ServicePolicySchema

The policy schema for a service, as a map of field names to types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_schema** | **Dict[str, object]** |  | 

## Example

```python
from equinix.services.accessv1.models.service_policy_schema import ServicePolicySchema

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePolicySchema from a JSON string
service_policy_schema_instance = ServicePolicySchema.from_json(json)
# print the JSON string representation of the object
print(ServicePolicySchema.to_json())

# convert the object into a dict
service_policy_schema_dict = service_policy_schema_instance.to_dict()
# create an instance of ServicePolicySchema from a dict
service_policy_schema_from_dict = ServicePolicySchema.from_dict(service_policy_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


