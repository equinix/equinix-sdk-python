# VersionDetails

Software version details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cause** | [**VersionDetails**](VersionDetails.md) |  | [optional] 
**version** | **str** | Version. | [optional] 
**image_name** | **str** | Image name. | [optional] 
**version_date_time** | **datetime** | The date the software was released. | [optional] 
**retire_date_time** | **datetime** | The date the software will no longer be available. | [optional] 
**status** | [**VersionDetailsStatus**](VersionDetailsStatus.md) |  | [optional] 
**stable_version** | **bool** | Whether this is a stable version. | [optional] 
**allowed_upgradable_versions** | **List[str]** | List of allowed upgradable versions. | [optional] 
**supported_license_types** | [**List[VersionDetailsSupportedLicenseTypesInner]**](VersionDetailsSupportedLicenseTypesInner.md) | Supported license types. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.version_details import VersionDetails

# TODO update the JSON string below
json = "{}"
# create an instance of VersionDetails from a JSON string
version_details_instance = VersionDetails.from_json(json)
# print the JSON string representation of the object
print(VersionDetails.to_json())

# convert the object into a dict
version_details_dict = version_details_instance.to_dict()
# create an instance of VersionDetails from a dict
version_details_from_dict = VersionDetails.from_dict(version_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


