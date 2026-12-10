# PicturesDocumentRequestServiceDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**camera_provided_by** | [**PicturesDocumentRequestServiceDetailsCameraProvidedBy**](PicturesDocumentRequestServiceDetailsCameraProvidedBy.md) |  | [optional] 
**specific_date_and_time** | **bool** | Would you like to request a specific date and time? If true, Scheduling should not be STANDARD. If documentOnly is false, this field is mandatory. | [optional] 
**document_only** | **bool** | Do you need documents or pictures? Set true if you need documents. | 
**description** | **str** | Descrption of the Photo/Document. If documentOnly is false, this field is mandatory. | [optional] 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.pictures_document_request_service_details import PicturesDocumentRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of PicturesDocumentRequestServiceDetails from a JSON string
pictures_document_request_service_details_instance = PicturesDocumentRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(PicturesDocumentRequestServiceDetails.to_json())

# convert the object into a dict
pictures_document_request_service_details_dict = pictures_document_request_service_details_instance.to_dict()
# create an instance of PicturesDocumentRequestServiceDetails from a dict
pictures_document_request_service_details_from_dict = PicturesDocumentRequestServiceDetails.from_dict(pictures_document_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


