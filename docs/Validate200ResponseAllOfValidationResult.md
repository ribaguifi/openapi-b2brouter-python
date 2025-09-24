# Validate200ResponseAllOfValidationResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **object** | Status validation of the validated document. - If xsd or sch or model are ´invalid,´ the global status will be ´invalid´. - If sch is ´valid_with_warnings´, the global status will be ´valid_with_warnings´. - If xsd and sch and model are ´valid´, the global status will be ´valid´. - If xsd and sch are ´not_applicable´ and model is ´valid´ the global status will be ´valid´. - If xsd and sch are ´not_applicable´ and model is ´invalid´ the global status will be ´invalid´.  | [optional] 
**xsd** | [**Validate200ResponseAllOfValidationResultXsd**](Validate200ResponseAllOfValidationResultXsd.md) |  | [optional] 
**sch** | [**Validate200ResponseAllOfValidationResultXsd**](Validate200ResponseAllOfValidationResultXsd.md) |  | [optional] 
**model** | [**Validate200ResponseAllOfValidationResultModel**](Validate200ResponseAllOfValidationResultModel.md) |  | [optional] 

## Example

```python
from openapi_client.models.validate200_response_all_of_validation_result import Validate200ResponseAllOfValidationResult

# TODO update the JSON string below
json = "{}"
# create an instance of Validate200ResponseAllOfValidationResult from a JSON string
validate200_response_all_of_validation_result_instance = Validate200ResponseAllOfValidationResult.from_json(json)
# print the JSON string representation of the object
print(Validate200ResponseAllOfValidationResult.to_json())

# convert the object into a dict
validate200_response_all_of_validation_result_dict = validate200_response_all_of_validation_result_instance.to_dict()
# create an instance of Validate200ResponseAllOfValidationResult from a dict
validate200_response_all_of_validation_result_from_dict = Validate200ResponseAllOfValidationResult.from_dict(validate200_response_all_of_validation_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


