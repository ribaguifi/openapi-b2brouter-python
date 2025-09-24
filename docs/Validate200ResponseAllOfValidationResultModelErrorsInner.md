# Validate200ResponseAllOfValidationResultModelErrorsInner

Representation of a invoice model error

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attribute** | **str** | Invoice field that has the error | [optional] 
**message** | **str** | Description of the error encountered | [optional] 
**type** | **str** | Error code associated | [optional] 

## Example

```python
from openapi_client.models.validate200_response_all_of_validation_result_model_errors_inner import Validate200ResponseAllOfValidationResultModelErrorsInner

# TODO update the JSON string below
json = "{}"
# create an instance of Validate200ResponseAllOfValidationResultModelErrorsInner from a JSON string
validate200_response_all_of_validation_result_model_errors_inner_instance = Validate200ResponseAllOfValidationResultModelErrorsInner.from_json(json)
# print the JSON string representation of the object
print(Validate200ResponseAllOfValidationResultModelErrorsInner.to_json())

# convert the object into a dict
validate200_response_all_of_validation_result_model_errors_inner_dict = validate200_response_all_of_validation_result_model_errors_inner_instance.to_dict()
# create an instance of Validate200ResponseAllOfValidationResultModelErrorsInner from a dict
validate200_response_all_of_validation_result_model_errors_inner_from_dict = Validate200ResponseAllOfValidationResultModelErrorsInner.from_dict(validate200_response_all_of_validation_result_model_errors_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


