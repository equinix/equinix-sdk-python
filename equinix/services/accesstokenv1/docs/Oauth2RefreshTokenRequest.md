# Oauth2RefreshTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_id** | **str** | API Consumer Key available under \&quot;My Apps\&quot; in developer portal | 
**client_secret** | **str** | API Consumer secret available under \&quot;My Apps\&quot; in developer portal | 
**refresh_token** | **str** | The OAuth2 refresh_token retrieved from the previous successful Access Token API call | 

## Example

```python
from equinix.services.accesstokenv1.models.oauth2_refresh_token_request import Oauth2RefreshTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of Oauth2RefreshTokenRequest from a JSON string
oauth2_refresh_token_request_instance = Oauth2RefreshTokenRequest.from_json(json)
# print the JSON string representation of the object
print(Oauth2RefreshTokenRequest.to_json())

# convert the object into a dict
oauth2_refresh_token_request_dict = oauth2_refresh_token_request_instance.to_dict()
# create an instance of Oauth2RefreshTokenRequest from a dict
oauth2_refresh_token_request_from_dict = Oauth2RefreshTokenRequest.from_dict(oauth2_refresh_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


