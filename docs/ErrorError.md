# ErrorError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | A unique error code identifying the type of error. | [optional] 
**message** | **str** | A human-readable error message providing more context about the error. | [optional] 
**param** | **str** | The parameter in the request that caused the error (if applicable). | [optional] 
**type** | **str** | The type of error, often mirrors the error code for clarity. | [optional] 

## Example

```python
from openapi_client.models.error_error import ErrorError

# TODO update the JSON string below
json = "{}"
# create an instance of ErrorError from a JSON string
error_error_instance = ErrorError.from_json(json)
# print the JSON string representation of the object
print(ErrorError.to_json())

# convert the object into a dict
error_error_dict = error_error_instance.to_dict()
# create an instance of ErrorError from a dict
error_error_from_dict = ErrorError.from_dict(error_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


