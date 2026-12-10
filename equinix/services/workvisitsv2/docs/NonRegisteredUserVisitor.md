# NonRegisteredUserVisitor

Contact information of a non-registered contact, including contact details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** | First name of the visitor. | 
**last_name** | **str** | Last name of the visitor. | 
**company_name** | **str** | Name of the company. | 
**details** | [**List[VisitorContactsRequestDetails]**](VisitorContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.non_registered_user_visitor import NonRegisteredUserVisitor

# TODO update the JSON string below
json = "{}"
# create an instance of NonRegisteredUserVisitor from a JSON string
non_registered_user_visitor_instance = NonRegisteredUserVisitor.from_json(json)
# print the JSON string representation of the object
print(NonRegisteredUserVisitor.to_json())

# convert the object into a dict
non_registered_user_visitor_dict = non_registered_user_visitor_instance.to_dict()
# create an instance of NonRegisteredUserVisitor from a dict
non_registered_user_visitor_from_dict = NonRegisteredUserVisitor.from_dict(non_registered_user_visitor_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


