# MoveJumperCableRequestServiceDetails

Move Jumper Cable Service Details Object. Please fill out the Cable ID, Current Device (Name, Slot, Port) and New Device (Name, Slot, Port) details for each jumper cable and attach it to the form or complete scope of work text box when 'Quantity' is greater than 1. You may mix jumper types but if you require more than 12 jumpers ran, the site will contact you for scheduling of your request based on parts and availability. Please select the best option for your scheduling needs. If 'Quantity' is 1, then below 'currentDeviceDetails' and 'newDeviceDetails' objects are mandatory.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quantity** | [**MoveJumperCableRequestServiceDetailsQuantity**](MoveJumperCableRequestServiceDetailsQuantity.md) |  | 
**cable_id** | **str** | Enter Cable ID or ‘None’ if not applicable. This field is mandatory if &#39;Quantity&#39; is 1. | [optional] 
**current_device_details** | [**Device**](Device.md) |  | [optional] 
**new_device_details** | [**Device**](Device.md) |  | [optional] 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.move_jumper_cable_request_service_details import MoveJumperCableRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MoveJumperCableRequestServiceDetails from a JSON string
move_jumper_cable_request_service_details_instance = MoveJumperCableRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(MoveJumperCableRequestServiceDetails.to_json())

# convert the object into a dict
move_jumper_cable_request_service_details_dict = move_jumper_cable_request_service_details_instance.to_dict()
# create an instance of MoveJumperCableRequestServiceDetails from a dict
move_jumper_cable_request_service_details_from_dict = MoveJumperCableRequestServiceDetails.from_dict(move_jumper_cable_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


