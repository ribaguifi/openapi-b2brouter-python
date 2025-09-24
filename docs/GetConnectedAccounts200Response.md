# GetConnectedAccounts200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accounts** | [**List[Account]**](Account.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.get_connected_accounts200_response import GetConnectedAccounts200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetConnectedAccounts200Response from a JSON string
get_connected_accounts200_response_instance = GetConnectedAccounts200Response.from_json(json)
# print the JSON string representation of the object
print(GetConnectedAccounts200Response.to_json())

# convert the object into a dict
get_connected_accounts200_response_dict = get_connected_accounts200_response_instance.to_dict()
# create an instance of GetConnectedAccounts200Response from a dict
get_connected_accounts200_response_from_dict = GetConnectedAccounts200Response.from_dict(get_connected_accounts200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


