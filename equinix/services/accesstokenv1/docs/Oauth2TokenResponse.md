# Oauth2TokenResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**access_token** | **str** | the OAuth2 Bearer token required to access Equinix API&#39;s | 
**token_timeout** | **str** | The max validity in seconds for this access_token | [default to '3599 (60 minutes)']
**user_name** | **str** | The Equinix user account to which this token is associated with | 
**token_type** | **str** | The type of access_token returned in this response | [default to 'Bearer']
**refresh_token** | **str** | The OAuth2 refresh token which could be used to retrieve a new access_token without user credentials. The refresh_token has a max validity of 60 days after which a new Access Token request must be made. Refresh token is Not returned for \&quot;client_credentials\&quot; grant type | [optional] 
**refresh_token_timeout** | **str** | The max validity in seconds for the refresh_token. This field is not retruned for the \&quot;client_credentials\&quot; grant type | [optional] [default to '5182560 (60 days)']

## Example

```python
from equinix.services.accesstokenv1.models.oauth2_token_response import Oauth2TokenResponse

# TODO update the JSON string below
json = "{}"
# create an instance of Oauth2TokenResponse from a JSON string
oauth2_token_response_instance = Oauth2TokenResponse.from_json(json)
# print the JSON string representation of the object
print(Oauth2TokenResponse.to_json())

# convert the object into a dict
oauth2_token_response_dict = oauth2_token_response_instance.to_dict()
# create an instance of Oauth2TokenResponse from a dict
oauth2_token_response_from_dict = Oauth2TokenResponse.from_dict(oauth2_token_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


