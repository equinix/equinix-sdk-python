# ContactInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contact_type** | [**ContactInfoContactType**](ContactInfoContactType.md) |  | 
**user_name** | **str** | User Name | [optional] 
**name** | **str** | Technical Contact Name | [optional] 
**email** | **str** | Contact Email | [optional] 
**work_phone_country_code** | **str** | Primary Phone of the contact | [optional] 
**work_phone** | **str** | Primary Phone of the contact | [optional] 
**work_phone_pref_to_call** | [**ContactInfoWorkPhonePrefToCall**](ContactInfoWorkPhonePrefToCall.md) |  | [optional] 
**mobile_phone_country_code** | **str** | Mobile Phone of the contact | [optional] 
**mobile_phone** | **str** | Mobile Phone of the contact | [optional] 
**mobile_phone_pref_to_call** | [**ContactInfoWorkPhonePrefToCall**](ContactInfoWorkPhonePrefToCall.md) |  | [optional] 
**work_phone_time_zone** | [**TimeZoneEnum**](TimeZoneEnum.md) |  | [optional] 
**mobile_phone_time_zone** | [**TimeZoneEnum**](TimeZoneEnum.md) |  | [optional] 

## Example

```python
from equinix.services.workvisitv1.models.contact_info import ContactInfo

# TODO update the JSON string below
json = "{}"
# create an instance of ContactInfo from a JSON string
contact_info_instance = ContactInfo.from_json(json)
# print the JSON string representation of the object
print(ContactInfo.to_json())

# convert the object into a dict
contact_info_dict = contact_info_instance.to_dict()
# create an instance of ContactInfo from a dict
contact_info_from_dict = ContactInfo.from_dict(contact_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


