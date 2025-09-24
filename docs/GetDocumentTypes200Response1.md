# GetDocumentTypes200Response1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_types** | [**List[DocumentType]**](DocumentType.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_document_types200_response1 import GetDocumentTypes200Response1

# TODO update the JSON string below
json = "{}"
# create an instance of GetDocumentTypes200Response1 from a JSON string
get_document_types200_response1_instance = GetDocumentTypes200Response1.from_json(json)
# print the JSON string representation of the object
print(GetDocumentTypes200Response1.to_json())

# convert the object into a dict
get_document_types200_response1_dict = get_document_types200_response1_instance.to_dict()
# create an instance of GetDocumentTypes200Response1 from a dict
get_document_types200_response1_from_dict = GetDocumentTypes200Response1.from_dict(get_document_types200_response1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


