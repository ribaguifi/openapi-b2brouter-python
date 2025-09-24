# ClientReducedClientOfficesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Client&#39;s office ID | [optional] 
**edi_code** | **str** |  | [optional] 
**integration_code** | **str** | Internal code of the client&#39;s office in the ERP.  It is used by B2Brouter in the integration process to assign the document to this customer  | [optional] 

## Example

```python
from openapi_client.models.client_reduced_client_offices_inner import ClientReducedClientOfficesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ClientReducedClientOfficesInner from a JSON string
client_reduced_client_offices_inner_instance = ClientReducedClientOfficesInner.from_json(json)
# print the JSON string representation of the object
print(ClientReducedClientOfficesInner.to_json())

# convert the object into a dict
client_reduced_client_offices_inner_dict = client_reduced_client_offices_inner_instance.to_dict()
# create an instance of ClientReducedClientOfficesInner from a dict
client_reduced_client_offices_inner_from_dict = ClientReducedClientOfficesInner.from_dict(client_reduced_client_offices_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


