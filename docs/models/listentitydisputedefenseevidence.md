# ListEntityDisputeDefenseEvidence


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      | Example                                                          |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `file_id`                                                        | *str*                                                            | :heavy_check_mark:                                               | N/A                                                              | file_1A2B3C4D5E                                                  |
| `description`                                                    | *OptionalNullable[str]*                                          | :heavy_minus_sign:                                               | Description of the evidence.                                     | Shipping confirmation                                            |
| `type`                                                           | [models.EvidenceTypeResponse](../models/evidencetyperesponse.md) | :heavy_check_mark:                                               | The type of evidence attached to a dispute defense.              | shipping-proof                                                   |