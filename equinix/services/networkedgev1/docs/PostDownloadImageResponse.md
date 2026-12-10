# PostDownloadImageResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download_link** | **str** | The link to download the image | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.post_download_image_response import PostDownloadImageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of PostDownloadImageResponse from a JSON string
post_download_image_response_instance = PostDownloadImageResponse.from_json(json)
# print the JSON string representation of the object
print(PostDownloadImageResponse.to_json())

# convert the object into a dict
post_download_image_response_dict = post_download_image_response_instance.to_dict()
# create an instance of PostDownloadImageResponse from a dict
post_download_image_response_from_dict = PostDownloadImageResponse.from_dict(post_download_image_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


