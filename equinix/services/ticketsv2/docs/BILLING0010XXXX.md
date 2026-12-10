# BILLING0010XXXX

Provide Billing Tickets product specific details to support faster trouble resolution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invoice_id** | **str** | Invoice number / Identifier | [optional] 
**payment_id** | **str** | Payment number / Identifier | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.billing0010_xxxx import BILLING0010XXXX

# TODO update the JSON string below
json = "{}"
# create an instance of BILLING0010XXXX from a JSON string
billing0010_xxxx_instance = BILLING0010XXXX.from_json(json)
# print the JSON string representation of the object
print(BILLING0010XXXX.to_json())

# convert the object into a dict
billing0010_xxxx_dict = billing0010_xxxx_instance.to_dict()
# create an instance of BILLING0010XXXX from a dict
billing0010_xxxx_from_dict = BILLING0010XXXX.from_dict(billing0010_xxxx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


