# UserPublicKeyRequest

An object with public key details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**username** | **str** | Username. | [optional] 
**key_name** | **str** | Key name. This field may be required for some vendors. The keyName must be an existing keyName associated with an existing keyValue. To set up a new keyName and keyValue pair, call Create Public Key. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.user_public_key_request import UserPublicKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UserPublicKeyRequest from a JSON string
user_public_key_request_instance = UserPublicKeyRequest.from_json(json)
# print the JSON string representation of the object
print(UserPublicKeyRequest.to_json())

# convert the object into a dict
user_public_key_request_dict = user_public_key_request_instance.to_dict()
# create an instance of UserPublicKeyRequest from a dict
user_public_key_request_from_dict = UserPublicKeyRequest.from_dict(user_public_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


