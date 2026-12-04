# TaxSchemeVatTreatmentResponse

The VAT situation applied to this group of billable variants. Defaults to `standard` when omitted.

## Example Usage

```python
from mollie.models import TaxSchemeVatTreatmentResponse

value = TaxSchemeVatTreatmentResponse.STANDARD

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `STANDARD` | standard   |
| `EXEMPT`   | exempt     |