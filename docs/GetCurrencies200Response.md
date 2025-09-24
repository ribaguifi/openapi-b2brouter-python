# GetCurrencies200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currencies** | [**List[Currency]**](Currency.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_currencies200_response import GetCurrencies200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetCurrencies200Response from a JSON string
get_currencies200_response_instance = GetCurrencies200Response.from_json(json)
# print the JSON string representation of the object
print(GetCurrencies200Response.to_json())

# convert the object into a dict
get_currencies200_response_dict = get_currencies200_response_instance.to_dict()
# create an instance of GetCurrencies200Response from a dict
get_currencies200_response_from_dict = GetCurrencies200Response.from_dict(get_currencies200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


