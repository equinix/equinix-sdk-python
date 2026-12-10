# Note

Extra information about a given entity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique identifier of the note | [optional] 
**reference_id** | **str** | Unique identifier for referencing notes. | [optional] 
**created_date_time** | **datetime** | Date and time of the note creation in UTC timezone | [optional] 
**text** | **str** | The content of the note | [optional] 
**author** | **str** | Author of the notes | [optional] 
**type** | [**NoteType**](NoteType.md) |  | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the orders. To learn about including attachments in your request, refer to Attachments API. | [optional] 

## Example

```python
from equinix.services.ordersv2.models.note import Note

# TODO update the JSON string below
json = "{}"
# create an instance of Note from a JSON string
note_instance = Note.from_json(json)
# print the JSON string representation of the object
print(Note.to_json())

# convert the object into a dict
note_dict = note_instance.to_dict()
# create an instance of Note from a dict
note_from_dict = Note.from_dict(note_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


