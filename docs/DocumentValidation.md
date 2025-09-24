# DocumentValidation

Represents a document validation as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**validation_result** | [**DocumentValidationValidationResult**](DocumentValidationValidationResult.md) |  | [optional] 

## Example

```python
from openapi_client.models.document_validation import DocumentValidation

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidation from a JSON string
document_validation_instance = DocumentValidation.from_json(json)
# print the JSON string representation of the object
print(DocumentValidation.to_json())

# convert the object into a dict
document_validation_dict = document_validation_instance.to_dict()
# create an instance of DocumentValidation from a dict
document_validation_from_dict = DocumentValidation.from_dict(document_validation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


