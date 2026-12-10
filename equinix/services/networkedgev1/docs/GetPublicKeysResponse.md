# GetPublicKeysResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[PublicKeyResponse]**](PublicKeyResponse.md) | Array of available public keys | 

## Example

```python
from equinix.services.networkedgev1.models.get_public_keys_response import GetPublicKeysResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetPublicKeysResponse from a JSON string
get_public_keys_response_instance = GetPublicKeysResponse.from_json(json)
# print the JSON string representation of the object
print(GetPublicKeysResponse.to_json())

# convert the object into a dict
get_public_keys_response_dict = get_public_keys_response_instance.to_dict()
# create an instance of GetPublicKeysResponse from a dict
get_public_keys_response_from_dict = GetPublicKeysResponse.from_dict(get_public_keys_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


