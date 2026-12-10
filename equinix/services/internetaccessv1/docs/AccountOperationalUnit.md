# AccountOperationalUnit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibxs** | [**List[OperationalUnitIbxs]**](OperationalUnitIbxs.md) |  | 
**metros** | [**List[OperationalUnitMetros]**](OperationalUnitMetros.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.account_operational_unit import AccountOperationalUnit

# TODO update the JSON string below
json = "{}"
# create an instance of AccountOperationalUnit from a JSON string
account_operational_unit_instance = AccountOperationalUnit.from_json(json)
# print the JSON string representation of the object
print(AccountOperationalUnit.to_json())

# convert the object into a dict
account_operational_unit_dict = account_operational_unit_instance.to_dict()
# create an instance of AccountOperationalUnit from a dict
account_operational_unit_from_dict = AccountOperationalUnit.from_dict(account_operational_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


