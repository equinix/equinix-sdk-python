# EquipmentInstallRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_reference_number** | **str** | You may use numbers and text in this field to enter reference information for your records. This will also appear in your reports and details. You may use this information to search for this content on the submitted requests page. | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**ibx_location** | [**IbxLocation**](IbxLocation.md) |  | 
**contacts** | [**List[ContactInfo]**](ContactInfo.md) | Use this array to pass ordering contact, notification contacts and technical contact. Only one ordering contact, technical contact is allowed. One or more notification contacts are allowed. Ordering and notification contacts are always registered customers with the customer portal. | 
**schedule** | [**ScheduleInfo**](ScheduleInfo.md) |  | 
**attachments** | [**List[Attachment]**](Attachment.md) | Use this to pass uploaded attachments. Attachments need to be uploaded using the attachments API. Maximum size of an attachment is 2MB with the following formats - bmp, jpg, jpeg, gif, png, tif, tiff, txt, doc, docx, xls, xlsx, ppt, pps, ppsx, pdf, and vsd. | [optional] 
**service_details** | [**EquipmentInstallRequestServiceDetails**](EquipmentInstallRequestServiceDetails.md) |  | 

## Example

```python
from equinix.services.smarthandsv1.models.equipment_install_request import EquipmentInstallRequest

# TODO update the JSON string below
json = "{}"
# create an instance of EquipmentInstallRequest from a JSON string
equipment_install_request_instance = EquipmentInstallRequest.from_json(json)
# print the JSON string representation of the object
print(EquipmentInstallRequest.to_json())

# convert the object into a dict
equipment_install_request_dict = equipment_install_request_instance.to_dict()
# create an instance of EquipmentInstallRequest from a dict
equipment_install_request_from_dict = EquipmentInstallRequest.from_dict(equipment_install_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


