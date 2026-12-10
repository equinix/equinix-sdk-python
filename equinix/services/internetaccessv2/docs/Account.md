# Account


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Account URI | 
**account_number** | **str** | Account identifier | 
**account_name** | **str** | Name of account | [optional] 
**org_id** | **str** | Customer organization identifier | [optional] 
**organization_name** | **str** | Customer organization name | [optional] 

## Example

```python
from equinix.services.internetaccessv2.models.account import Account

# TODO update the JSON string below
json = "{}"
# create an instance of Account from a JSON string
account_instance = Account.from_json(json)
# print the JSON string representation of the object
print(Account.to_json())

# convert the object into a dict
account_dict = account_instance.to_dict()
# create an instance of Account from a dict
account_from_dict = Account.from_dict(account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


