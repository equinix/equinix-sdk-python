# AccountAgreementsPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[AccountAgreementsData]**](AccountAgreementsData.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.account_agreements_page import AccountAgreementsPage

# TODO update the JSON string below
json = "{}"
# create an instance of AccountAgreementsPage from a JSON string
account_agreements_page_instance = AccountAgreementsPage.from_json(json)
# print the JSON string representation of the object
print(AccountAgreementsPage.to_json())

# convert the object into a dict
account_agreements_page_dict = account_agreements_page_instance.to_dict()
# create an instance of AccountAgreementsPage from a dict
account_agreements_page_from_dict = AccountAgreementsPage.from_dict(account_agreements_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


