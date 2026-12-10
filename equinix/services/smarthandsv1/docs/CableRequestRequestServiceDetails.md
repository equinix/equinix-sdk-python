# CableRequestRequestServiceDetails

Please fill out the Media Type, Connector Type and Length (Specify in cm or ft) for each jumper cable and attach it to the form or complete scope of work text box when 'Quantity' is greater than 1. You may mix jumper types but if you require more than 10 cables, the site will contact you for scheduling of your request based on parts and availability. Please select the best option for your scheduling needs. If 'Quantity' is 1, then below 'Media Type', 'Connector Type' and 'Length (feet/cm)' objects are mandatory.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**media_type** | [**CableRequestRequestServiceDetailsMediaType**](CableRequestRequestServiceDetailsMediaType.md) |  | [optional] 
**connector_type** | [**CableRequestRequestServiceDetailsConnectorType**](CableRequestRequestServiceDetailsConnectorType.md) |  | [optional] 
**length** | **str** | Length (feet/cm). | [optional] 
**quantity** | [**CableRequestRequestServiceDetailsQuantity**](CableRequestRequestServiceDetailsQuantity.md) |  | 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.cable_request_request_service_details import CableRequestRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CableRequestRequestServiceDetails from a JSON string
cable_request_request_service_details_instance = CableRequestRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(CableRequestRequestServiceDetails.to_json())

# convert the object into a dict
cable_request_request_service_details_dict = cable_request_request_service_details_instance.to_dict()
# create an instance of CableRequestRequestServiceDetails from a dict
cable_request_request_service_details_from_dict = CableRequestRequestServiceDetails.from_dict(cable_request_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


