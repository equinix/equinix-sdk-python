# RunJumperCableRequestServiceDetails

Move Jumper Cable Service Details Object. Please fill out the Media Type, Connector Type, Cable ID(optional), 'Should Equinix provide you Tx/Rx light levels, Yes Or No?', Devices to Connect details for Device#1 (Name/Panel, Device Slot, Device Ports) and Device#2(Optional) (Name/Panel, Device Slot, Device Ports) details for each jumper cable and attach it to the form or complete scope of work text box when 'Quantity' is greater than 1. If any device is being shipped to Equinix, please include the shipment number. You may mix jumper types but if you require more than 12 jumpers ran, the site will contact you for scheduling of your request based on parts and availability. Please select the best option for your scheduling needs. If ‘Quantity’ is 1, then ‘Jumper Type’, Media Type, Connector Type, 'Should Equinix provide you Tx/Rx light levels?' and Device details are mandatory.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quantity** | [**MoveJumperCableRequestServiceDetailsQuantity**](MoveJumperCableRequestServiceDetailsQuantity.md) |  | 
**jumper_type** | [**RunJumperCableRequestServiceDetailsJumperType**](RunJumperCableRequestServiceDetailsJumperType.md) |  | [optional] 
**media_type** | [**RunJumperCableRequestServiceDetailsMediaType**](RunJumperCableRequestServiceDetailsMediaType.md) |  | [optional] 
**connector** | [**RunJumperCableRequestServiceDetailsConnector**](RunJumperCableRequestServiceDetailsConnector.md) |  | [optional] 
**cable_id** | **str** | Cable ID | [optional] 
**provide_tx_rx_light_levels** | **bool** | Provide Tx/Rx Light Levels | [optional] 
**device_details** | [**List[Device]**](Device.md) |  | [optional] 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.run_jumper_cable_request_service_details import RunJumperCableRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of RunJumperCableRequestServiceDetails from a JSON string
run_jumper_cable_request_service_details_instance = RunJumperCableRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(RunJumperCableRequestServiceDetails.to_json())

# convert the object into a dict
run_jumper_cable_request_service_details_dict = run_jumper_cable_request_service_details_instance.to_dict()
# create an instance of RunJumperCableRequestServiceDetails from a dict
run_jumper_cable_request_service_details_from_dict = RunJumperCableRequestServiceDetails.from_dict(run_jumper_cable_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


