# Assignment

Customer assignment details. This information's is available for reseller

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Customer name of assigned plans | [optional] 
**account_number** | **str** | Customer account number of assigned plans | [optional] 
**status** | [**AssignmentStatus**](AssignmentStatus.md) |  | [optional] 
**eligible** | **bool** | When &#x60;true&#x60;, plans can be assigned to customers | [optional] 

## Example

```python
from equinix.services.supportplansv2.models.assignment import Assignment

# TODO update the JSON string below
json = "{}"
# create an instance of Assignment from a JSON string
assignment_instance = Assignment.from_json(json)
# print the JSON string representation of the object
print(Assignment.to_json())

# convert the object into a dict
assignment_dict = assignment_instance.to_dict()
# create an instance of Assignment from a dict
assignment_from_dict = Assignment.from_dict(assignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


