# MarkAsInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**StateInput**](StateInput.md) |  | 
**commit** | [**InvoiceMarkAsCommit**](InvoiceMarkAsCommit.md) |  | [optional] 
**reason** | **str** | To annotate the reason of the state change, if commit is &#39;with_mail&#39;, and the new state is &#39;accepted&#39;, &#39;refused&#39; or &#39;paid&#39;, the reason will be included in the mail sent to the client.  | [optional] 

## Example

```python
from openapi_client.models.mark_as_invoice_request import MarkAsInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MarkAsInvoiceRequest from a JSON string
mark_as_invoice_request_instance = MarkAsInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(MarkAsInvoiceRequest.to_json())

# convert the object into a dict
mark_as_invoice_request_dict = mark_as_invoice_request_instance.to_dict()
# create an instance of MarkAsInvoiceRequest from a dict
mark_as_invoice_request_from_dict = MarkAsInvoiceRequest.from_dict(mark_as_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


