# ACLDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interface_type** | [**ACLDetailsInterfaceType**](ACLDetailsInterfaceType.md) |  | [optional] 
**uuid** | **str** | The unique ID of ACL. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.acl_details import ACLDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ACLDetails from a JSON string
acl_details_instance = ACLDetails.from_json(json)
# print the JSON string representation of the object
print(ACLDetails.to_json())

# convert the object into a dict
acl_details_dict = acl_details_instance.to_dict()
# create an instance of ACLDetails from a dict
acl_details_from_dict = ACLDetails.from_dict(acl_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


