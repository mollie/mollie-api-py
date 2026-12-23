# Files

## Overview

### Available Operations

* [list](#list) - List files
* [upload](#upload) - Upload file
* [get](#get) - Get file

## list

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.
> At present, file uploads and downloads are only supported for dispute evidence.

Retrieves a list of files uploaded to the platform.

### Example Usage

<!-- UsageSnippet language="python" operationID="list-files" method="get" path="/v2/files" -->
```python
import mollie
from mollie import ClientSDK
import os


with ClientSDK(
    security=mollie.Security(
        api_key=os.getenv("CLIENT_API_KEY"),
    ),
) as client_sdk:

    res = client_sdk.files.list(limit=50, purpose=mollie.FilePurpose.DISPUTE_EVIDENCE, idempotency_key="123e4567-e89b-12d3-a456-426", x_client_signature="MEUCIQDx8sJvK3z...", x_client_signed_at="2025-01-01T12:00:00Z")

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `limit`                                                                                                                                                                                 | *OptionalNullable[int]*                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                      | The maximum number of items to return. Defaults to 50 items.                                                                                                                            | 50                                                                                                                                                                                      |
| `from_`                                                                                                                                                                                 | *OptionalNullable[str]*                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                      | Provide an ID to start the result set from the item with the given ID and onwards. This allows you to paginate the<br/>result set.                                                      |                                                                                                                                                                                         |
| `purpose`                                                                                                                                                                               | [Optional[models.FilePurpose]](../../models/filepurpose.md)                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                      | Filter files by purpose.                                                                                                                                                                | dispute-evidence                                                                                                                                                                        |
| `idempotency_key`                                                                                                                                                                       | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |
| `retries`                                                                                                                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                      | Configuration to override the default retry behavior of the client.                                                                                                                     |                                                                                                                                                                                         |

### Response

**[models.ListFilesResponse](../../models/listfilesresponse.md)**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| models.ErrorResponse | 400, 401, 403, 429   | application/hal+json |
| models.APIError      | 4XX, 5XX             | \*/\*                |

## upload

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.
> At present, file uploads and downloads are only supported for dispute evidence.

Uploads a file to the platform. The file must be sent as multipart/form-data and comply with RFC 2388.
Currently, only files with the purpose `dispute-evidence` are accepted.

### Example Usage

<!-- UsageSnippet language="python" operationID="upload-file" method="post" path="/v2/files" -->
```python
import mollie
from mollie import ClientSDK
import os


with ClientSDK(
    security=mollie.Security(
        api_key=os.getenv("CLIENT_API_KEY"),
    ),
) as client_sdk:

    res = client_sdk.files.upload(request_body={
        "file": {
            "file_name": "example.file",
            "content": open("example.file", "rb"),
        },
        "purpose": mollie.FilePurpose.DISPUTE_EVIDENCE,
        "profile_id": "pfl_5B8cwPMGnU",
    }, idempotency_key="123e4567-e89b-12d3-a456-426", x_client_signature="MEUCIQDx8sJvK3z...", x_client_signed_at="2025-01-01T12:00:00Z")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `request_body`                                                                                                                                                                          | [models.UploadFileRequestBody](../../models/uploadfilerequestbody.md)                                                                                                                   | :heavy_check_mark:                                                                                                                                                                      | N/A                                                                                                                                                                                     |                                                                                                                                                                                         |
| `idempotency_key`                                                                                                                                                                       | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |
| `retries`                                                                                                                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                      | Configuration to override the default retry behavior of the client.                                                                                                                     |                                                                                                                                                                                         |

### Response

**[models.EntityFile](../../models/entityfile.md)**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| models.ErrorResponse    | 400, 401, 413, 422, 429 | application/hal+json    |
| models.APIError         | 4XX, 5XX                | \*/\*                   |

## get

> 🚧 Beta feature
>
> This feature is currently in private beta, and the final specification may still change.
> At present, file uploads and downloads are only supported for dispute evidence.

Retrieves the details of a previously uploaded file.

### Example Usage

<!-- UsageSnippet language="python" operationID="get-file" method="get" path="/v2/files/{fileId}" -->
```python
import mollie
from mollie import ClientSDK
import os


with ClientSDK(
    security=mollie.Security(
        api_key=os.getenv("CLIENT_API_KEY"),
    ),
) as client_sdk:

    res = client_sdk.files.get(file_id="file_1A2B3C4D5E", idempotency_key="123e4567-e89b-12d3-a456-426", x_client_signature="MEUCIQDx8sJvK3z...", x_client_signed_at="2025-01-01T12:00:00Z")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                                                               | Type                                                                                                                                                                                    | Required                                                                                                                                                                                | Description                                                                                                                                                                             | Example                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `file_id`                                                                                                                                                                               | *str*                                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                      | Provide the ID of the related file.                                                                                                                                                     | file_1A2B3C4D5E                                                                                                                                                                         |
| `idempotency_key`                                                                                                                                                                       | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | A unique key to ensure idempotent requests. This key should be a UUID v4 string.                                                                                                        | 123e4567-e89b-12d3-a456-426                                                                                                                                                             |
| `x_client_signature`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | A cryptographic signature of the request, used to verify that it was sent by you and hasn't been tampered with. Required if you've enabled request signing for your integration.        | MEUCIQDx8sJvK3z...                                                                                                                                                                      |
| `x_client_signed_at`                                                                                                                                                                    | *Optional[str]*                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                      | The timestamp, in ISO 8601 format, at which you generated the `X-Client-Signature`. Required together with `X-Client-Signature` if you've enabled request signing for your integration. | 2025-01-01T12:00:00Z                                                                                                                                                                    |
| `retries`                                                                                                                                                                               | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                                        | :heavy_minus_sign:                                                                                                                                                                      | Configuration to override the default retry behavior of the client.                                                                                                                     |                                                                                                                                                                                         |

### Response

**[models.EntityFile](../../models/entityfile.md)**

### Errors

| Error Type              | Status Code             | Content Type            |
| ----------------------- | ----------------------- | ----------------------- |
| models.ErrorResponse    | 400, 401, 403, 404, 429 | application/hal+json    |
| models.APIError         | 4XX, 5XX                | \*/\*                   |