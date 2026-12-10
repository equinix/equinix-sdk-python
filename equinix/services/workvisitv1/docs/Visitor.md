# Visitor

Vistor Information, either username or (firstname,lastname,company) are mandatory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_name** | **str** | Equinix registered username. when username passed other attributes for vistor model will be ignored. | [optional] 
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**email** | **str** | Visitor Email | [optional] 
**mobile_phone_country_code** | **str** | Mobile country code of the visitor | [optional] 
**mobile_phone** | **str** | Phone number allowed special characters are -.() and spaces. First character should either be numeric digit or &#39;(&#39;. Last character should only be a numeric digit. | [optional] 

## Example

```python
from equinix.services.workvisitv1.models.visitor import Visitor

# TODO update the JSON string below
json = "{}"
# create an instance of Visitor from a JSON string
visitor_instance = Visitor.from_json(json)
# print the JSON string representation of the object
print(Visitor.to_json())

# convert the object into a dict
visitor_dict = visitor_instance.to_dict()
# create an instance of Visitor from a dict
visitor_from_dict = Visitor.from_dict(visitor_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


