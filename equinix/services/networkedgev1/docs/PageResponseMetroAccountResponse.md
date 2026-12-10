# PageResponseMetroAccountResponse

Paginated response for metro accounts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_create_url** | **str** | The URL to create a new account | [optional] 
**data** | [**List[MetroAccountResponse]**](MetroAccountResponse.md) | List of metro accounts | [optional] 
**error_message** | **str** | Error message | [optional] 
**error_code** | **str** | Error code | [optional] 
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.page_response_metro_account_response import PageResponseMetroAccountResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PageResponseMetroAccountResponse from a JSON string
page_response_metro_account_response_instance = PageResponseMetroAccountResponse.from_json(json)
# print the JSON string representation of the object
print(PageResponseMetroAccountResponse.to_json())

# convert the object into a dict
page_response_metro_account_response_dict = page_response_metro_account_response_instance.to_dict()
# create an instance of PageResponseMetroAccountResponse from a dict
page_response_metro_account_response_from_dict = PageResponseMetroAccountResponse.from_dict(page_response_metro_account_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


