# EvidenceTypeResponse

The type of evidence attached to a dispute defense.

## Example Usage

```python
from mollie.models import EvidenceTypeResponse

value = EvidenceTypeResponse.SHIPPING_PROOF

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `SHIPPING_PROOF`         | shipping-proof           |
| `CUSTOMER_COMMUNICATION` | customer-communication   |
| `REFUND_PROOF`           | refund-proof             |
| `CANCELLATION_POLICY`    | cancellation-policy      |
| `TERMS_OF_SERVICE`       | terms-of-service         |
| `RECEIPT`                | receipt                  |
| `OTHER`                  | other                    |