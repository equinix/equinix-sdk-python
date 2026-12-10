# EmailDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **str** | Identifier of the order/case the email is associated with. | [optional] 
**created_date_time** | **datetime** | Date and time the email was created. | [optional] 
**subject** | **str** | Subject of the email. | [optional] 
**email_content** | **str** | HTML Body content of the email. | [optional] 
**from_address** | **str** | Email address of the email author. | [optional] 
**to_address** | **str** | Semi-colon separated email address(es) of the email recipients. | [optional] 
**cc_address** | **str** | Semi-colon separated email address(es) of the email CC recipients. | [optional] 

## Example

```python
from equinix.services.supportv2.models.email_details_response import EmailDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of EmailDetailsResponse from a JSON string
email_details_response_instance = EmailDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(EmailDetailsResponse.to_json())

# convert the object into a dict
email_details_response_dict = email_details_response_instance.to_dict()
# create an instance of EmailDetailsResponse from a dict
email_details_response_from_dict = EmailDetailsResponse.from_dict(email_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


