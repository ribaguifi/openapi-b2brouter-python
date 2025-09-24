# DocumentValidationValidationResultXsd

Representation of the xsd validation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Validity status of document validation against the syntax schema (XSD). | [optional] 
**errors** | [**List[DocumentValidationValidationResultXsdErrorsInner]**](DocumentValidationValidationResultXsdErrorsInner.md) |  | [optional] 

## Example

```python
from openapi_client.models.document_validation_validation_result_xsd import DocumentValidationValidationResultXsd

# TODO update the JSON string below
json = "{}"
# create an instance of DocumentValidationValidationResultXsd from a JSON string
document_validation_validation_result_xsd_instance = DocumentValidationValidationResultXsd.from_json(json)
# print the JSON string representation of the object
print(DocumentValidationValidationResultXsd.to_json())

# convert the object into a dict
document_validation_validation_result_xsd_dict = document_validation_validation_result_xsd_instance.to_dict()
# create an instance of DocumentValidationValidationResultXsd from a dict
document_validation_validation_result_xsd_from_dict = DocumentValidationValidationResultXsd.from_dict(document_validation_validation_result_xsd_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


