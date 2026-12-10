# OrderingContact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Ordering Contact name | [optional] 
**email** | **str** | Ordering Contact email | [optional] 
**phone** | **str** | Ordering Contact phone | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.ordering_contact import OrderingContact

# TODO update the JSON string below
json = "{}"
# create an instance of OrderingContact from a JSON string
ordering_contact_instance = OrderingContact.from_json(json)
# print the JSON string representation of the object
print(OrderingContact.to_json())

# convert the object into a dict
ordering_contact_dict = ordering_contact_instance.to_dict()
# create an instance of OrderingContact from a dict
ordering_contact_from_dict = OrderingContact.from_dict(ordering_contact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


