# DocumentValidationValidationResultSch

Representation of the sch validation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Validity status of document validation against the business rules (Schematrons). | [optional] 
**schematrons** | **List[str]** | Schematrons used to validate the document. | [optional] 
**errors** | [**List[DocumentValidationValidationResultSchErrorsInner]**](DocumentValidationValidationResultSchErrorsInner.md) |  | [optional] 
**warnings** | [**List[DocumentValidationValidationResultSchWarningsInner]**](DocumentValidationValidationResultSchWarningsInner.md) |  | [optional] 

## Example

```python
from openapi_client.models.document_validation_validation_result_sch import DocumentValidationValidationResultSch

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidationValidationResultSch from a JSON string
document_validation_validation_result_sch_instance = DocumentValidationValidationResultSch.from_json(json)
# print the JSON string representation of the object
print(DocumentValidationValidationResultSch.to_json())

# convert the object into a dict
document_validation_validation_result_sch_dict = document_validation_validation_result_sch_instance.to_dict()
# create an instance of DocumentValidationValidationResultSch from a dict
document_validation_validation_result_sch_from_dict = DocumentValidationValidationResultSch.from_dict(document_validation_validation_result_sch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


