# DocumentValidationValidationResultSchWarningsInner

Representation of an sch warning

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Schematron rule code with which the warning was found | [optional] 
**category** | **str** | Schematron model with which the warning was found | [optional] 
**message** | **str** | Description of the warning encountered | [optional] 
**property_path** | **str** | Path of the property that has given the warning | [optional] 

## Example

```python
from openapi_client.models.document_validation_validation_result_sch_warnings_inner import DocumentValidationValidationResultSchWarningsInner

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidationValidationResultSchWarningsInner from a JSON string
document_validation_validation_result_sch_warnings_inner_instance = DocumentValidationValidationResultSchWarningsInner.from_json(json)
# print the JSON string representation of the object
print(DocumentValidationValidationResultSchWarningsInner.to_json())

# convert the object into a dict
document_validation_validation_result_sch_warnings_inner_dict = document_validation_validation_result_sch_warnings_inner_instance.to_dict()
# create an instance of DocumentValidationValidationResultSchWarningsInner from a dict
document_validation_validation_result_sch_warnings_inner_from_dict = DocumentValidationValidationResultSchWarningsInner.from_dict(document_validation_validation_result_sch_warnings_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


