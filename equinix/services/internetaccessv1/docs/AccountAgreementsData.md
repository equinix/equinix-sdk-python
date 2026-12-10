# AccountAgreementsData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** |  | [optional] 
**type** | [**AccountAgreementsDataType**](AccountAgreementsDataType.md) |  | [optional] 
**valid** | **bool** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.account_agreements_data import AccountAgreementsData

# TODO update the JSON string below
json = "{}"
# create an instance of AccountAgreementsData from a JSON string
account_agreements_data_instance = AccountAgreementsData.from_json(json)
# print the JSON string representation of the object
print(AccountAgreementsData.to_json())

# convert the object into a dict
account_agreements_data_dict = account_agreements_data_instance.to_dict()
# create an instance of AccountAgreementsData from a dict
account_agreements_data_from_dict = AccountAgreementsData.from_dict(account_agreements_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


