# PartyNewRelationship


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | Organization representative email address. | 
**name** | **str** | Organization name. | 

## Example

```python
from equinix.services.diloav1.models.party_new_relationship import PartyNewRelationship

# TODO update the JSON string below
json = "{}"
# create an instance of PartyNewRelationship from a JSON string
party_new_relationship_instance = PartyNewRelationship.from_json(json)
# print the JSON string representation of the object
print(PartyNewRelationship.to_json())

# convert the object into a dict
party_new_relationship_dict = party_new_relationship_instance.to_dict()
# create an instance of PartyNewRelationship from a dict
party_new_relationship_from_dict = PartyNewRelationship.from_dict(party_new_relationship_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


