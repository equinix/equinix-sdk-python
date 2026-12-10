# PartyNewRelationshipDef

Party interface for Customer Organization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | Organization representative email address. | 
**name** | **str** | Organization name. | 

## Example

```python
from equinix.services.diloav1.models.party_new_relationship_def import PartyNewRelationshipDef

# TODO update the JSON string below
json = "{}"
# create an instance of PartyNewRelationshipDef from a JSON string
party_new_relationship_def_instance = PartyNewRelationshipDef.from_json(json)
# print the JSON string representation of the object
print(PartyNewRelationshipDef.to_json())

# convert the object into a dict
party_new_relationship_def_dict = party_new_relationship_def_instance.to_dict()
# create an instance of PartyNewRelationshipDef from a dict
party_new_relationship_def_from_dict = PartyNewRelationshipDef.from_dict(party_new_relationship_def_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


