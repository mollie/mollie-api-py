# PricingRateSource

Indicates where this pricing rate comes from.

## Example Usage

```python
from mollie.models import PricingRateSource

value = PricingRateSource.BASE

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name      | Value     |
| --------- | --------- |
| `BASE`    | base      |
| `SEGMENT` | segment   |
| `DEFAULT` | default   |