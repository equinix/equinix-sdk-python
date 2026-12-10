# BillingAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **str** | Billing account ID. | [optional] 
**account_number** | **str** | Billing account number. | [optional] 
**account_name** | **str** | Billing account name. | [optional] 
**currency** | **str** | Billing account currency. | [optional] 
**billing_country** | **str** | Billing account country. | [optional] 
**account_status** | [**AccountStatus**](AccountStatus.md) |  | [optional] 
**is_global** | **bool** | Indicator for billing account type. true &#x3D; Global billing account, false &#x3D; Local billing account | [optional] 
**is_po_required** | **bool** | Indicator for pucharse order required. | [optional] 
**is_signature_required** | **bool** | Indicator for signature required. | [optional] 
**is_reseller** | **bool** | Indicator for reseller. | [optional] 
**is_sub_customer** | **bool** | Indicator for sub customer. | [optional] 
**created_datetime** | **datetime** | Billing Account created datetime | [optional] 
**last_modified_datetime** | **datetime** | Billing account last modified datetime | [optional] 

## Example

```python
from equinix.services.basv2.models.billing_account import BillingAccount

# TODO update the JSON string below
json = "{}"
# create an instance of BillingAccount from a JSON string
billing_account_instance = BillingAccount.from_json(json)
# print the JSON string representation of the object
print(BillingAccount.to_json())

# convert the object into a dict
billing_account_dict = billing_account_instance.to_dict()
# create an instance of BillingAccount from a dict
billing_account_from_dict = BillingAccount.from_dict(billing_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


