# Account


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**number** | **str** | Account Number | 
**name** | **str** | Name of Account | 
**pricing_enabled** | **bool** | Pricing enabled for account | [optional] 
**pricing_enforced** | **bool** | Pricing enforced for account | [optional] 
**po_tracking** | **bool** | PO Tracking Account | [optional] 
**cabinets** | [**List[Cabinets]**](Cabinets.md) | List of Cabinets | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.account import Account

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


