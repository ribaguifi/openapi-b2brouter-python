# DocumentType

Specifies the format of a specific document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;).  | [optional] 
**name** | **str** | Name | [optional] 
**document** | **str** | Document | [optional] 
**countries** | **List[str]** |  | [optional] 
**can_export** | **bool** | True if the document type can be sent. | [optional] 
**can_import** | **bool** | True if the document type can be received. | [optional] 

## Example

```python
from openapi_client.models.document_type import DocumentType

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentType from a JSON string
document_type_instance = DocumentType.from_json(json)
# print the JSON string representation of the object
print(DocumentType.to_json())

# convert the object into a dict
document_type_dict = document_type_instance.to_dict()
# create an instance of DocumentType from a dict
document_type_from_dict = DocumentType.from_dict(document_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


