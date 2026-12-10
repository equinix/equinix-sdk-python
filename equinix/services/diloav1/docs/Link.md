# Link

An element describing the current document's relationship to a designated external resource.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rel** | [**LinkRel**](LinkRel.md) |  | 
**href** | **str** | An absolute URL that is the subject of the link&#39;s context, such as a link to a service profile or set of statistics. | 
**method** | [**LinkMethod**](LinkMethod.md) |  | [optional] 
**content_type** | **str** | MIME type indicating the document format. Syntax complies with IETF RFC 6838. | [optional] 
**authenticate** | **bool** | Flag showing whether authentication is required to access the linked resource. The default value is false. | [optional] 

## Example

```python
from equinix.services.diloav1.models.link import Link

# TODO update the JSON string below
json = "{}"
# create an instance of Link from a JSON string
link_instance = Link.from_json(json)
# print the JSON string representation of the object
print(Link.to_json())

# convert the object into a dict
link_dict = link_instance.to_dict()
# create an instance of Link from a dict
link_from_dict = Link.from_dict(link_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


