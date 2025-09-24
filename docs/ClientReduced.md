# ClientReduced

Client object with reduced attributes

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Client ID | [optional] [readonly] 
**taxcode** | **str** | TaxCode | [optional] 
**name** | **str** | Name | [optional] 
**country** | **str** | Country name to which the company belongs. | [optional] 
**project** | [**ClientReducedProject**](ClientReducedProject.md) |  | [optional] 
**edi_code** | **str** |  | [optional] [readonly] 
**integration_code** | **str** | Internal code of the client in the ERP.  It is used by B2Brouter in the integration process to assign the document to this customer  | [optional] 
**created_at** | **datetime** | Date and time when the client record was created | [optional] [readonly] 
**updated_at** | **datetime** | Date and time when the client record was last updated | [optional] [readonly] 
**client_offices** | [**List[ClientReducedClientOfficesInner]**](ClientReducedClientOfficesInner.md) | List of client offices | [optional] [readonly] 

## Example

```python
from openapi_client.models.client_reduced import ClientReduced

# TODO update the JSON string below
json = "{}"
# create an instance of ClientReduced from a JSON string
client_reduced_instance = ClientReduced.from_json(json)
# print the JSON string representation of the object
print(ClientReduced.to_json())

# convert the object into a dict
client_reduced_dict = client_reduced_instance.to_dict()
# create an instance of ClientReduced from a dict
client_reduced_from_dict = ClientReduced.from_dict(client_reduced_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


