# PartyCustomerOrganizationDef

Party interface for Customer Organization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_ids** | **List[str]** | Customer organization identifiers. | 
**name** | **str** | Customer organization name. | 
**contacts** | [**List[Contact]**](Contact.md) | Organization contact information. | 

## Example

```python
from equinix.services.diloav1.models.party_customer_organization_def import PartyCustomerOrganizationDef

# TODO update the JSON string below
json = "{}"
# create an instance of PartyCustomerOrganizationDef from a JSON string
party_customer_organization_def_instance = PartyCustomerOrganizationDef.from_json(json)
# print the JSON string representation of the object
print(PartyCustomerOrganizationDef.to_json())

# convert the object into a dict
party_customer_organization_def_dict = party_customer_organization_def_instance.to_dict()
# create an instance of PartyCustomerOrganizationDef from a dict
party_customer_organization_def_from_dict = PartyCustomerOrganizationDef.from_dict(party_customer_organization_def_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


