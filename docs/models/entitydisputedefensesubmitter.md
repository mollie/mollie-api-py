# EntityDisputeDefenseSubmitter

Indicates who submitted the dispute defense.

## Example Usage

```python
from mollie.models import EntityDisputeDefenseSubmitter

value = EntityDisputeDefenseSubmitter.CUSTOMER

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `CUSTOMER`       | customer         |
| `PAYMENT_METHOD` | payment-method   |
| `ME`             | me               |