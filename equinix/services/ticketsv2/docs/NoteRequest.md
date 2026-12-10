# NoteRequest

Additional notes about a given entity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | The text of the note. | 
**reference_id** | **str** | Reference identification related to troubleshooting activity. | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the ticket. e.g. picture of broken device, scanned copy of bill or charge. To learn about including attachments in your request, see POST Attachments API. | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.note_request import NoteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NoteRequest from a JSON string
note_request_instance = NoteRequest.from_json(json)
# print the JSON string representation of the object
print(NoteRequest.to_json())

# convert the object into a dict
note_request_dict = note_request_instance.to_dict()
# create an instance of NoteRequest from a dict
note_request_from_dict = NoteRequest.from_dict(note_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


