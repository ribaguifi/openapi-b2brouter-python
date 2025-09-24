# StateInput

Valid states for an issued invoice:  * `new` - The initial status of an issued invoice.  * `sent` - The invoice has been sent successfully.  * `accepted` - When the invoice is marked as accepted.  * `registered` -  When a registered notification has been received or manually marked as registered.  * `refused` - When a refused notification has been received or manually marked as refused.  * `closed` - Is a final state.  Valid states for a received invoice:  * `new` - The initial status of an issued invoice or the invoice is manually marked as new.  * `paid` - When the invoice has been paid or the invoice is marked manually as paid.  * `accepted` - When the invoice is marked as accepted.  * `refused` - When the invoice is marked as refused.  * `annotated` - When the invoice is marked annotated.  Valid states for an issued simplified invoice:  * `new` - The initial status of an issued simplified invoice.  * `sent` - The invoice has been sent successfully.  * `closed` - Is a final state.  Valid states for an issued self-invoice:  * `paid` - When the invoice has been paid or the invoice is marked manually as paid.  * `accepted` - When the invoice is marked as accepted.  * `registered` -  When a registered notification has been received or manually marked as registered.  * `closed` - Is a final state. 

## Enum

* `NEW` (value: `'new'`)

* `SENT` (value: `'sent'`)

* `ACCEPTED` (value: `'accepted'`)

* `REGISTERED` (value: `'registered'`)

* `REFUSED` (value: `'refused'`)

* `CLOSED` (value: `'closed'`)

* `PAID` (value: `'paid'`)

* `ANNOTATED` (value: `'annotated'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


