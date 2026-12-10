# SshUserOperationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ssh_user_uuid** | **str** | Required for DELETE operation. | [optional] 
**action** | [**SshUserOperationRequestAction**](SshUserOperationRequestAction.md) |  | 
**ssh_username** | **str** | SSH User name | [optional] 
**ssh_password** | **str** | SSH Password | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.ssh_user_operation_request import SshUserOperationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SshUserOperationRequest from a JSON string
ssh_user_operation_request_instance = SshUserOperationRequest.from_json(json)
# print the JSON string representation of the object
print(SshUserOperationRequest.to_json())

# convert the object into a dict
ssh_user_operation_request_dict = ssh_user_operation_request_instance.to_dict()
# create an instance of SshUserOperationRequest from a dict
ssh_user_operation_request_from_dict = SshUserOperationRequest.from_dict(ssh_user_operation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


