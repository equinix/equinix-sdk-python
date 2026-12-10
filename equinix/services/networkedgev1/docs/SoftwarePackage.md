# SoftwarePackage

Software package details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Software package name | [optional] 
**package_code** | **str** | Software package code | [optional] 
**license_type** | [**SoftwarePackageLicenseType**](SoftwarePackageLicenseType.md) |  | [optional] 
**version_details** | [**List[VersionDetails]**](VersionDetails.md) | List of software version details | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.software_package import SoftwarePackage

# TODO update the JSON string below
json = "{}"
# create an instance of SoftwarePackage from a JSON string
software_package_instance = SoftwarePackage.from_json(json)
# print the JSON string representation of the object
print(SoftwarePackage.to_json())

# convert the object into a dict
software_package_dict = software_package_instance.to_dict()
# create an instance of SoftwarePackage from a dict
software_package_from_dict = SoftwarePackage.from_dict(software_package_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


