# DocumentValidationValidationResultSchErrorsInner

Representation of an sch error

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Schematron rule code with which the error was found | [optional] 
**category** | **str** | Schematron model with which the error was found | [optional] 
**message** | **str** | Description of the error encountered | [optional] 
**property_path** | **str** | Path of the property that has given the error | [optional] 

## Example

```python
from openapi_client.models.document_validation_validation_result_sch_errors_inner import DocumentValidationValidationResultSchErrorsInner

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidationValidationResultSchErrorsInner from a JSON string
document_validation_validation_result_sch_errors_inner_instance = DocumentValidationValidationResultSchErrorsInner.from_json(json)
# print the JSON string representation of the object
print(DocumentValidationValidationResultSchErrorsInner.to_json())

# convert the object into a dict
document_validation_validation_result_sch_errors_inner_dict = document_validation_validation_result_sch_errors_inner_instance.to_dict()
# create an instance of DocumentValidationValidationResultSchErrorsInner from a dict
document_validation_validation_result_sch_errors_inner_from_dict = DocumentValidationValidationResultSchErrorsInner.from_dict(document_validation_validation_result_sch_errors_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


