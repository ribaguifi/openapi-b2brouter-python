# DocumentValidationValidationResultInfo

Metadata about the validated document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_type_code** | **str** | The document type code of the validated document. If the document type cannot be defined, the value is &#39;unknown&#39;. | [optional] 
**model** | **str** | Indicates the type of business document that was validated. If the document is not well formed, the value is &#39;unknown&#39;. | [optional] 

## Example

```python
from openapi_client.models.document_validation_validation_result_info import DocumentValidationValidationResultInfo

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidationValidationResultInfo from a JSON string
document_validation_validation_result_info_instance = DocumentValidationValidationResultInfo.from_json(json)
# print the JSON string representation of the object
print(DocumentValidationValidationResultInfo.to_json())

# convert the object into a dict
document_validation_validation_result_info_dict = document_validation_validation_result_info_instance.to_dict()
# create an instance of DocumentValidationValidationResultInfo from a dict
document_validation_validation_result_info_from_dict = DocumentValidationValidationResultInfo.from_dict(document_validation_validation_result_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


