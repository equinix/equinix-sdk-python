# Oauth2TokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_name** | **str** | Deprecated - The Equinix username used to access portals | [optional] 
**user_password** | **str** | Deprecated - The Equinix user password used to access portals | [optional] 
**client_id** | **str** | API Consumer Key available under \&quot;My Apps\&quot; in developer portal | 
**client_secret** | **str** | API Consumer secret available under \&quot;My Apps\&quot; in developer portal | 
**grant_type** | **str** | The OAuth2 grant type used for authorization. Supported values are \&quot;password\&quot; &amp; \&quot;client_credentials\&quot;. user_name and password is not considered in case this value is \&quot;client_credentials\&quot;. If the grant_type is not passed, by default it would consider \&quot;password\&quot; type in which user_name and password is required. Note that the password grant type is deprecated. Recommended to use grant_type of &#39;client_credentials&#39; instead. | [optional] 
**password_encoding** | **str** | For enhanced security, you may encrypt the password value while requesting for an access_token. Currently only \&quot;md5-b64\&quot; hashing is supported. Any other value would treat password value as raw string | [optional] [default to 'none']

## Example

```python
from equinix.services.accesstokenv1.models.oauth2_token_request import Oauth2TokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of Oauth2TokenRequest from a JSON string
oauth2_token_request_instance = Oauth2TokenRequest.from_json(json)
# print the JSON string representation of the object
print(Oauth2TokenRequest.to_json())

# convert the object into a dict
oauth2_token_request_dict = oauth2_token_request_instance.to_dict()
# create an instance of Oauth2TokenRequest from a dict
oauth2_token_request_from_dict = Oauth2TokenRequest.from_dict(oauth2_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


