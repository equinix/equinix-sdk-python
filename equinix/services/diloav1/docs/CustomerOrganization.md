# CustomerOrganization

Customer organization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_ids** | **List[str]** | Organization identifiers. | [optional] 
**name** | **str** | Organization name | [optional] 

## Example

```python
from equinix.services.diloav1.models.customer_organization import CustomerOrganization

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerOrganization from a JSON string
customer_organization_instance = CustomerOrganization.from_json(json)
# print the JSON string representation of the object
print(CustomerOrganization.to_json())

# convert the object into a dict
customer_organization_dict = customer_organization_instance.to_dict()
# create an instance of CustomerOrganization from a dict
customer_organization_from_dict = CustomerOrganization.from_dict(customer_organization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


