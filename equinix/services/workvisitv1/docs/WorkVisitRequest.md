# WorkVisitRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactInfo]**](ContactInfo.md) | Use this array to pass ordering contact, notification contacts and technical contact. Only one ordering contact, technical contact is allowed. One or more notification contacts are allowed. Ordering and notification contacts are always registered customers with the customer portal. Only username and contactType are valid for ordering and notification contacts, all other attributes will be ignored. &lt;br&gt; &lt;br&gt; Technical contact is optional. workPhoneCountryCode, workPhone and workPhonePrefToCall attributes are mandatory for Technical Contact(when Provided).  &lt;br&gt;&lt;br&gt;  If notification contact is not available to pass, please use ordering contact as notification contact also. &lt;br&gt;  | 
**customer_reference_number** | **str** | You may use numbers and text in this field to enter reference information for your records. This will also appear in your reports and details. You may use this information to search for this content on the submitted requests page. | [optional] 
**ibx_location** | [**IbxLocation**](IbxLocation.md) |  | 
**attachments** | [**List[Attachment]**](Attachment.md) | Use this to pass uploaded attachments. Attachments need to be uploaded using the attachments API | [optional] 
**service_details** | [**ServiceDetail**](ServiceDetail.md) |  | 

## Example

```python
from equinix.services.workvisitv1.models.work_visit_request import WorkVisitRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkVisitRequest from a JSON string
work_visit_request_instance = WorkVisitRequest.from_json(json)
# print the JSON string representation of the object
print(WorkVisitRequest.to_json())

# convert the object into a dict
work_visit_request_dict = work_visit_request_instance.to_dict()
# create an instance of WorkVisitRequest from a dict
work_visit_request_from_dict = WorkVisitRequest.from_dict(work_visit_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


