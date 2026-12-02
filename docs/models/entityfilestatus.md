# EntityFileStatus

The current status of the file.

## Example Usage

```python
from mollie.models import EntityFileStatus

value = EntityFileStatus.PENDING

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `PENDING`  | pending    |
| `ACCEPTED` | accepted   |
| `REJECTED` | rejected   |
| `FAILED`   | failed     |