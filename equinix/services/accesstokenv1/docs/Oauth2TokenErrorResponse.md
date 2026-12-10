# Oauth2TokenErrorResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error_domain** | **str** | The module associated with this error | 
**error_title** | **str** | The error title | 
**error_code** | **str** | The code used to identify the error category | 
**developer_message** | **str** | The error message to be used for auditing purpose by the consuming application | 
**error_message** | **str** | The error message which could be displayed to the end user | 

## Example

```python
from equinix.services.accesstokenv1.models.oauth2_token_error_response import Oauth2TokenErrorResponse

# TODO update the JSON string below
json = "{}"
# create an instance of Oauth2TokenErrorResponse from a JSON string
oauth2_token_error_response_instance = Oauth2TokenErrorResponse.from_json(json)
# print the JSON string representation of the object
print(Oauth2TokenErrorResponse.to_json())

# convert the object into a dict
oauth2_token_error_response_dict = oauth2_token_error_response_instance.to_dict()
# create an instance of Oauth2TokenErrorResponse from a dict
oauth2_token_error_response_from_dict = Oauth2TokenErrorResponse.from_dict(oauth2_token_error_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


