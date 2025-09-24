# DocumentValidationValidationResult

Contains the information result about the document's validation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**info** | [**DocumentValidationValidationResultInfo**](DocumentValidationValidationResultInfo.md) |  | [optional] 
**status** | **str** | Status validation of the validated document. - If xsd or sch are ´invalid,´ the global status will be ´invalid´. - If sch is ´valid_with_warnings´, the global status will be ´valid_with_warnings´. - If xsd and sch are ´valid´, the global status will be ´valid´.  | [optional] 
**xsd** | [**DocumentValidationValidationResultXsd**](DocumentValidationValidationResultXsd.md) |  | [optional] 
**sch** | [**DocumentValidationValidationResultSch**](DocumentValidationValidationResultSch.md) |  | [optional] 

## Example

```python
from openapi_client.models.document_validation_validation_result import DocumentValidationValidationResult

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidationValidationResult from a JSON string
document_validation_validation_result_instance = DocumentValidationValidationResult.from_json(json)
# print the JSON string representation of the object
print(DocumentValidationValidationResult.to_json())

# convert the object into a dict
document_validation_validation_result_dict = document_validation_validation_result_instance.to_dict()
# create an instance of DocumentValidationValidationResult from a dict
document_validation_validation_result_from_dict = DocumentValidationValidationResult.from_dict(document_validation_validation_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


