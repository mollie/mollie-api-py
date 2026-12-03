# ListEntityDisputeStatus

The current status of the dispute.

## Example Usage

```python
from mollie.models import ListEntityDisputeStatus

value = ListEntityDisputeStatus.OPEN

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `OPEN`              | open                |
| `RESPONSE_REQUIRED` | response-required   |
| `UNDER_REVIEW`      | under-review        |
| `LOST`              | lost                |
| `WON`               | won                 |