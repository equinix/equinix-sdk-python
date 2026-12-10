# AccountPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[AccountDetails]**](AccountDetails.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.account_page import AccountPage

# TODO update the JSON string below
json = "{}"
# create an instance of AccountPage from a JSON string
account_page_instance = AccountPage.from_json(json)
# print the JSON string representation of the object
print(AccountPage.to_json())

# convert the object into a dict
account_page_dict = account_page_instance.to_dict()
# create an instance of AccountPage from a dict
account_page_from_dict = AccountPage.from_dict(account_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


