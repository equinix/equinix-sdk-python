# SshUserCreateResponse

Response for SSH user creation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | The ID of the newly created SSH user. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.ssh_user_create_response import SshUserCreateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SshUserCreateResponse from a JSON string
ssh_user_create_response_instance = SshUserCreateResponse.from_json(json)
# print the JSON string representation of the object
print(SshUserCreateResponse.to_json())

# convert the object into a dict
ssh_user_create_response_dict = ssh_user_create_response_instance.to_dict()
# create an instance of SshUserCreateResponse from a dict
ssh_user_create_response_from_dict = SshUserCreateResponse.from_dict(ssh_user_create_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


