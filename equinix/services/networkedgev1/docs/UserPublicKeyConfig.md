# UserPublicKeyConfig

An object with public key details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**username** | **str** | Username. | [optional] 
**public_key_name** | **str** | Key name. | [optional] 
**public_key** | **str** | The public key. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.user_public_key_config import UserPublicKeyConfig

# TODO update the JSON string below
json = "{}"
# create an instance of UserPublicKeyConfig from a JSON string
user_public_key_config_instance = UserPublicKeyConfig.from_json(json)
# print the JSON string representation of the object
print(UserPublicKeyConfig.to_json())

# convert the object into a dict
user_public_key_config_dict = user_public_key_config_instance.to_dict()
# create an instance of UserPublicKeyConfig from a dict
user_public_key_config_from_dict = UserPublicKeyConfig.from_dict(user_public_key_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


