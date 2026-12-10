# SshUsers

Details of an SSH user

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ssh_username** | **str** | sshUsername. This should be minimum 3 and maximum 32 characters and include alphanumeric characters, dash, and underscore. | [optional] 
**ssh_password** | **str** | sshPassword | [optional] 
**ssh_user_uuid** | **str** | sshUserUuid | [optional] 
**action** | [**SshUsersAction**](SshUsersAction.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.ssh_users import SshUsers

# TODO update the JSON string below
json = "{}"
# create an instance of SshUsers from a JSON string
ssh_users_instance = SshUsers.from_json(json)
# print the JSON string representation of the object
print(SshUsers.to_json())

# convert the object into a dict
ssh_users_dict = ssh_users_instance.to_dict()
# create an instance of SshUsers from a dict
ssh_users_from_dict = SshUsers.from_dict(ssh_users_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


