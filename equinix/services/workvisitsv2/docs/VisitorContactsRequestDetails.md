# VisitorContactsRequestDetails

Contact details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactsRequestDetailsType**](ContactsRequestDetailsType.md) |  | 
**value** | **str** | Value of related &#x60;type&#x60;. Input email address when type is of &#x60;EMAIL&#x60; and mobile number for type &#x60;MOBILE&#x60;. Prefix phone number with country code (i.e +1 for US)  if you are using mobile number. | 

## Example

```python
from equinix.services.workvisitsv2.models.visitor_contacts_request_details import VisitorContactsRequestDetails

# TODO update the JSON string below
json = "{}"
# create an instance of VisitorContactsRequestDetails from a JSON string
visitor_contacts_request_details_instance = VisitorContactsRequestDetails.from_json(json)
# print the JSON string representation of the object
print(VisitorContactsRequestDetails.to_json())

# convert the object into a dict
visitor_contacts_request_details_dict = visitor_contacts_request_details_instance.to_dict()
# create an instance of VisitorContactsRequestDetails from a dict
visitor_contacts_request_details_from_dict = VisitorContactsRequestDetails.from_dict(visitor_contacts_request_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


