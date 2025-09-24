# Validate200ResponseAllOfValidationResultModel

Representation of the B2Brouter model validation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Validity status of document validation against the B2Brouter invoice model rules. | [optional] 
**errors** | [**List[Validate200ResponseAllOfValidationResultModelErrorsInner]**](Validate200ResponseAllOfValidationResultModelErrorsInner.md) |  | [optional] 

## Example

```python
from openapi_client.models.validate200_response_all_of_validation_result_model import Validate200ResponseAllOfValidationResultModel

# TODO update the JSON string below
json = "{}"
# create an instance of Validate200ResponseAllOfValidationResultModel from a JSON string
validate200_response_all_of_validation_result_model_instance = Validate200ResponseAllOfValidationResultModel.from_json(json)
# print the JSON string representation of the object
print(Validate200ResponseAllOfValidationResultModel.to_json())

# convert the object into a dict
validate200_response_all_of_validation_result_model_dict = validate200_response_all_of_validation_result_model_instance.to_dict()
# create an instance of Validate200ResponseAllOfValidationResultModel from a dict
validate200_response_all_of_validation_result_model_from_dict = Validate200ResponseAllOfValidationResultModel.from_dict(validate200_response_all_of_validation_result_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


