# TroubleTicketTypeAdditionalDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sub_categories** | **List[str]** |  | [optional] 
**enabled_ibxs** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.trouble_ticket_type_additional_details import TroubleTicketTypeAdditionalDetails

# TODO update the JSON string below
json = "{}"
# create an instance of TroubleTicketTypeAdditionalDetails from a JSON string
trouble_ticket_type_additional_details_instance = TroubleTicketTypeAdditionalDetails.from_json(json)
# print the JSON string representation of the object
print(TroubleTicketTypeAdditionalDetails.to_json())

# convert the object into a dict
trouble_ticket_type_additional_details_dict = trouble_ticket_type_additional_details_instance.to_dict()
# create an instance of TroubleTicketTypeAdditionalDetails from a dict
trouble_ticket_type_additional_details_from_dict = TroubleTicketTypeAdditionalDetails.from_dict(trouble_ticket_type_additional_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


