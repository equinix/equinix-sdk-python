# ListOfDownloadableImages

Details of a downloadable image

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **str** | The unique Id of the downloadable link. | [optional] 
**device_type** | [**DeviceTypeCode**](DeviceTypeCode.md) |  | [optional] 
**image_name** | **str** | Name of the image. | [optional] 
**version** | **str** | Device version | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.list_of_downloadable_images import ListOfDownloadableImages

# TODO update the JSON string below
json = "{}"
# create an instance of ListOfDownloadableImages from a JSON string
list_of_downloadable_images_instance = ListOfDownloadableImages.from_json(json)
# print the JSON string representation of the object
print(ListOfDownloadableImages.to_json())

# convert the object into a dict
list_of_downloadable_images_dict = list_of_downloadable_images_instance.to_dict()
# create an instance of ListOfDownloadableImages from a dict
list_of_downloadable_images_from_dict = ListOfDownloadableImages.from_dict(list_of_downloadable_images_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


