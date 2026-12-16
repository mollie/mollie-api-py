# PaymentResponseEmbeddedEmbedded

An object with the embedded resources you requested via the `embed` query string parameter. Only present
when the `embed` parameter was used.


## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `captures`                                                                                    | List[[models.CaptureResponse](../models/captureresponse.md)]                                  | :heavy_minus_sign:                                                                            | The captures created for this payment. Only present when `embed=captures` is requested.       |
| `refunds`                                                                                     | List[[models.RefundResponse](../models/refundresponse.md)]                                    | :heavy_minus_sign:                                                                            | The refunds created for this payment. Only present when `embed=refunds` is requested.         |
| `chargebacks`                                                                                 | List[[models.EntityChargeback](../models/entitychargeback.md)]                                | :heavy_minus_sign:                                                                            | The chargebacks created for this payment. Only present when `embed=chargebacks` is requested. |