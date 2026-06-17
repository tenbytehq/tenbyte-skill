# Set Up Object Storage (S3)

This walkthrough creates an S3-compatible bucket, generates access keys, and connects to it from the AWS SDK using Tenbyte's S3 endpoint.

## Prerequisites

- A Tenbyte Cloud API key.
- The AWS CLI or an AWS SDK installed for the final step.

---

## Step 1 — Create a bucket

Create a bucket with `PUT /storage/bucket`. This endpoint takes a **form-encoded** body; `name` is required.

```bash
curl -X PUT https://api.tenbytecloud.com/v1/storage/bucket \
  -H "apikey: <YOUR_API_KEY>" \
  -d "name=app-assets"
```

Response:

```json
{
  "name": "app-assets",
  "size_bytes": 0,
  "billing_account_id": 129093,
  "num_objects": 0
}
```

---

## Step 2 — Generate access keys

Generate an S3 access/secret key pair with `POST /storage/user/keys`. No body is required.

```bash
curl -X POST https://api.tenbytecloud.com/v1/storage/user/keys \
  -H "apikey: <YOUR_API_KEY>"
```

Response:

```json
[
  { "accessKey": "44PW...BC", "secretKey": "etxH...O1", "userId": "user+test@example.com" }
]
```

Store the `secretKey` securely — it's used to sign S3 requests and is shown when generated.

---

## Step 3 — Look up the S3 endpoint

Fetch the S3-compatible endpoint your SDK should target with `GET /storage/api/s3`.

```bash
curl https://api.tenbytecloud.com/v1/storage/api/s3 \
  -H "apikey: <YOUR_API_KEY>"
```

Response:

```json
{ "url": "https://s3.tenbytecloud.com:8080/" }
```

---

## Step 4 — Connect with the AWS SDK

Point any S3-compatible client at that endpoint using your generated keys.

Using the AWS CLI:

```bash
export AWS_ACCESS_KEY_ID="44PW...BC"
export AWS_SECRET_ACCESS_KEY="etxH...O1"

aws s3 ls \
  --endpoint-url https://s3.tenbytecloud.com:8080/

aws s3 cp ./logo.png s3://app-assets/logo.png \
  --endpoint-url https://s3.tenbytecloud.com:8080/
```

Using boto3 (Python):

```python
import boto3

s3 = boto3.client(
    "s3",
    endpoint_url="https://s3.tenbytecloud.com:8080/",
    aws_access_key_id="44PW...BC",
    aws_secret_access_key="etxH...O1",
)

s3.upload_file("logo.png", "app-assets", "logo.png")
```

---

## Notes

- The S3 endpoint (`GET /storage/api/s3`) and the keys are independent of the `apikey` used for the management API — SDK calls authenticate with the access/secret key pair, not the `apikey` header.
- List your buckets with `GET /storage/bucket/list`; inspect or delete a single bucket with `GET` / `DELETE /storage/bucket`.
- Revoke key pairs with `DELETE /storage/user/keys`.

## Next steps

- Serve bucket contents through the CDN by creating a distribution with an `s3`-type origin.
