# WorkvisitAdditionalDetailsVisitorsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**registered_users** | **List[str]** | Username of a registered user. | 
**first_name** | **str** | First name of the visitor. | 
**last_name** | **str** | Last name of the visitor. | 
**company_name** | **str** | Name of the company. | 
**details** | [**List[VisitorContactsRequestDetails]**](VisitorContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.workvisit_additional_details_visitors_inner import WorkvisitAdditionalDetailsVisitorsInner

# TODO update the JSON string below
json = "{}"
# create an instance of WorkvisitAdditionalDetailsVisitorsInner from a JSON string
workvisit_additional_details_visitors_inner_instance = WorkvisitAdditionalDetailsVisitorsInner.from_json(json)
# print the JSON string representation of the object
print(WorkvisitAdditionalDetailsVisitorsInner.to_json())

# convert the object into a dict
workvisit_additional_details_visitors_inner_dict = workvisit_additional_details_visitors_inner_instance.to_dict()
# create an instance of WorkvisitAdditionalDetailsVisitorsInner from a dict
workvisit_additional_details_visitors_inner_from_dict = WorkvisitAdditionalDetailsVisitorsInner.from_dict(workvisit_additional_details_visitors_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


