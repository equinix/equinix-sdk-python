# Email

Email conversation attached to the case. e.g. email conversation with a technician, email conversation with a customer, etc...

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identifier of the email. | [optional] 
**created_date_time** | **datetime** | Date and time the email was created. | [optional] 
**subject** | **str** | Subject of the email. | [optional] 
**author_name** | **str** | Name of the email author. | [optional] 
**from_address** | **str** | Email address of the email author. | [optional] 
**to_address** | **str** | Email address of the email recipient. | [optional] 

## Example

```python
from equinix.services.supportv2.models.email import Email

# TODO update the JSON string below
json = "{}"
# create an instance of Email from a JSON string
email_instance = Email.from_json(json)
# print the JSON string representation of the object
print(Email.to_json())

# convert the object into a dict
email_dict = email_instance.to_dict()
# create an instance of Email from a dict
email_from_dict = Email.from_dict(email_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


