# ListPricingRatesSource

Indicates the pricing rate source. This endpoint never returns `segment`, since it
isn't scoped to a pricing segment.

## Example Usage

```python
from mollie.models import ListPricingRatesSource

value = ListPricingRatesSource.BASE
```


## Values

| Name      | Value     |
| --------- | --------- |
| `BASE`    | base      |
| `DEFAULT` | default   |