# Note


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Identifier of the note | [optional] 
**created_date_time** | **datetime** | The date and time the note was created. | [optional] 
**text** | **str** | The text of the note | [optional] 
**author** | **str** | Username or system name that created the note. | [optional] 
**reference_id** | **str** | Reference identification related to troubleshooting activity. | [optional] 
**type** | [**NoteType**](NoteType.md) |  | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the ticket. e.g. picture of broken device, scanned copy of bill or charge. To learn about including attachments in your request, see POST Attachments API. | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.note import Note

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


