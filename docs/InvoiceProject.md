# InvoiceProject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID Project | [optional] 
**name** | **str** | Project Name | [optional] 

## Example

```python
from openapi_client.models.invoice_project import InvoiceProject

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceProject from a JSON string
invoice_project_instance = InvoiceProject.from_json(json)
# print the JSON string representation of the object
print(InvoiceProject.to_json())

# convert the object into a dict
invoice_project_dict = invoice_project_instance.to_dict()
# create an instance of InvoiceProject from a dict
invoice_project_from_dict = InvoiceProject.from_dict(invoice_project_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


