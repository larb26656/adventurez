# S3 presigned POST vs presigned PUT

Research notes for browser direct uploads. Primary sources only: `docs.aws.amazon.com`, the AWS SDK for JavaScript v3 source (`aws/aws-sdk-js-v3`), and the SigV4 implementation that package calls (`smithy-lang/smithy-typescript`). No blog posts.

SDK behavior below was also checked by running the published packages `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`, and `@aws-sdk/s3-presigned-post` at version **3.1188.0** (10 Dec 2026) with example credentials. Those runs confirm what the source does. They are not a substitute for the quotes.

## Canonical URLs

| Topic | URL |
| --- | --- |
| Browser-based uploads using POST (SigV4) | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-UsingHTTPPOST.html |
| Creating an HTML form (SigV4) | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTForms.html |
| POST policy, condition matching, operators | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html |
| POST example (field names, case, file order) | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-post-example.html |
| Uploading objects with presigned URLs | https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html |
| Download and upload objects with presigned URLs (expiry, credentials) | https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html |
| Presigning with query parameters (SigV4) | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-query-string-auth.html |
| Canonical request / signing key lifetime | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sig-v4-header-based-auth.html |
| PutObject | https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html |
| Uploading objects (5 GB PUT, multipart) | https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html |
| Error responses (`InvalidPolicyDocument`, field order) | https://docs.aws.amazon.com/AmazonS3/latest/developerguide/ErrorResponses.html |
| CORS elements | https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html |
| CORS evaluation | https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html |
| JS SDK v3 CORS example | https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/cors.html |
| `createPresignedPost` API docs (README mirror) | https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-s3-presigned-post/ |
| `createPresignedPost` source | https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/src/createPresignedPost.ts |
| POST condition types | https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/src/types.ts |
| POST field-name constants | https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/src/constants.ts |
| `getSignedUrl` | https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-request-presigner/src/getSignedUrl.ts |
| S3 presigner (`content-type` unsignable) | https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-request-presigner/src/presigner.ts |
| SigV4 `presign` | https://github.com/smithy-lang/smithy-typescript/blob/main/packages/signature-v4/src/SignatureV4.ts |

The older Signature Version 2 form page is a different list of exceptions. Do not use it for SigV4: https://docs.aws.amazon.com/AmazonS3/latest/developerguide/HTTPPOSTForms.html

## 1. Presigned PUT

### What the signature covers

A presigned URL is query-string SigV4. The user-guide page says that creating one requires a bucket, an object key, an HTTP method, and an expiration interval:

> An HTTP method (`GET` for downloading objects, `PUT` for uploading, `HEAD` for reading object metadata, etc)

Source: [Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html), opening section.

The canonical request that is signed has this shape ([Signature calculations, Task 1](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sig-v4-header-based-auth.html)):

```
HTTPMethod
CanonicalURI
CanonicalQueryString
CanonicalHeaders
SignedHeaders
HashedPayload
```

That page says `HTTPMethod` is one of GET, PUT, HEAD, and DELETE, and `CanonicalURI` is the absolute path (the object key path). Header names in the canonical headers are lowercase, and each value is the exact trimmed value.

For a presigned URL specifically, [Authenticating Requests: Using Query Parameters](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-query-string-auth.html) says the canonical request differs in these ways:

> You don't include a payload hash in the Canonical Request, because when you create a presigned URL, you don't know the payload content because the URL is used to upload an arbitrary payload. Instead, you use a constant string `UNSIGNED-PAYLOAD`.

> The Canonical Query String must include all the query parameters from the preceding table except for `X-Amz-Signature`.

> Canonical Headers must include the HTTP `host` header. If you plan to include any of the `x-amz-*` headers, these headers must also be added for signature calculation. You can optionally add all other headers that you plan to include in your request.

The query parameters that carry authentication are `X-Amz-Algorithm`, `X-Amz-Credential`, `X-Amz-Date`, `X-Amz-Expires`, `X-Amz-SignedHeaders`, `X-Amz-Signature`, and optionally `X-Amz-Security-Token`. Same page.

So a presigned PUT signature covers:

- the HTTP method (`PUT` for `PutObject`)
- the object key, as the canonical URI
- the expiry, because `X-Amz-Expires` is in the canonical query string
- the signed headers listed in `X-Amz-SignedHeaders`, each with its exact value
- the payload marker `UNSIGNED-PAYLOAD`, not a hash of the body bytes

`PutObject` request syntax is `PUT /Key+ HTTP/1.1` followed by headers and then `Body` ([PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html), Request Syntax). The upload user-guide example sends the file as the PUT body:

> `curl -X PUT -T "/path/to/file" "presigned URL"`

Source: [Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html). That is the raw object bytes, not a multipart form.

### Content-Type on a presigned PUT

SigV4 allows Content-Type to be a signed header. It is one of the "other headers" you can add. If it is signed, the canonical header is the exact value (`content-type:image/jpeg`), not a prefix or a list.

The S3 user-guide boto3 sample passes `ContentType` into `generate_presigned_url` and then says:

> Make sure to include the same content type that was used when generating the URL

and the troubleshooting list says:

> Make sure the content type in your upload request matches the content type specified when generating the URL

Source: [Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html), Python section and "Troubleshooting SignatureDoesNotMatch errors". That sample is boto3, not `@aws-sdk/client-s3`.

**JS SDK v3 does not sign `Content-Type` by default.** `S3RequestPresigner.prepareRequest` always does:

```ts
unsignableHeaders.add("content-type");
```

Source: [presigner.ts](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-request-presigner/src/presigner.ts).

`getCanonicalHeaders` skips a header that is in `unsignableHeaders` unless that same name is also in `signableHeaders` ([getCanonicalHeaders.ts](https://github.com/smithy-lang/smithy-typescript/blob/main/packages/signature-v4/src/getCanonicalHeaders.ts)).

Run against 3.1188.0:

| `PutObjectCommand` input | `getSignedUrl` options | `X-Amz-SignedHeaders` |
| --- | --- | --- |
| `ContentType: "image/jpeg"` | `{ expiresIn: 3600 }` | `host` |
| `ContentType: "image/jpeg"` | `{ expiresIn: 3600, signableHeaders: new Set(["content-type"]) }` | `content-type;host` |
| `ContentType` + `ContentLength: 1234` | `{ signableHeaders: new Set(["content-type"]) }` | `content-length;content-type;host` |

Before signing, the request headers in that last case were `content-type: image/jpeg` and `content-length: 1234`, method `PUT`, path `/photos/a.jpg`. `content-type` was on the request in every case. It entered the signature only when `signableHeaders` included it.

`moveHeadersToQuery` hoists `x-amz-*` headers into the query string. It does not hoist `content-type` or `content-length` unless they are listed in `hoistableHeaders` ([moveHeadersToQuery.ts](https://github.com/smithy-lang/smithy-typescript/blob/main/packages/signature-v4/src/moveHeadersToQuery.ts)). A signed Content-Type or Content-Length therefore stays an HTTP header the client must send. It is not a query parameter.

### Upload size: exact Content-Length vs a range

`content-length-range` is documented only as a POST policy condition. It does not appear in the presigned-URL or query-auth pages read for this note.

There is no AWS sentence, in the pages read, that says "presigned URLs do not support limiting upload size the way POST policies do." That conclusion follows from what those pages do document:

- POST policies have a range operator. See section 2.
- PutObject's `Content-Length` is one number: "Size of the body in bytes." ([PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html), URI Request Parameters).
- A signed header is an exact `name:value` pair in the canonical request. There is no range syntax in the canonical-header rules.
- The presigned payload hash is the constant `UNSIGNED-PAYLOAD`, so the body bytes themselves are not what the signature checks.

**Can you sign an exact Content-Length?** Yes, with this SDK. `content-length` is not in `ALWAYS_UNSIGNABLE_HEADERS` ([signature-v4 constants.ts](https://github.com/smithy-lang/smithy-typescript/blob/main/packages/signature-v4/src/constants.ts)). Passing `ContentLength: 1234` on `PutObjectCommand` put `content-length: 1234` on the request and added `content-length` to `X-Amz-SignedHeaders`. The client must send that exact header value. A different length fails the signature. That is one exact size, not a min-max range.

**Can you enforce a min-max range on a presigned PUT?** Not with anything documented for query-string presigning. `content-length-range` is a POST policy operator only.

Related error, if the header and body disagree: `IncompleteBody`, "You did not provide the number of bytes specified by the Content-Length HTTP header." ([Error responses](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/ErrorResponses.html)).

### `getSignedUrl` call shape

README ([s3-request-presigner/README.md](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-request-presigner/README.md)):

```js
const url = await getSignedUrl(client, command, { expiresIn: 3600 });
```

> You can get signed URL for other S3 operations too, like `PutObjectCommand`. `expiresIn` config from the examples above is optional. If not set, it's default at `900`.

The function signature in [getSignedUrl.ts](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-request-presigner/src/getSignedUrl.ts) is:

```ts
getSignedUrl(client, command, options: RequestPresigningArguments = {}): Promise<string>
```

`presign` forwards `expiresIn`, `signableHeaders`, `unsignableHeaders`, `hoistableHeaders`, `unhoistableHeaders`, `signingDate`, `signingRegion`, and `signingService` ([SignatureV4.ts](https://github.com/smithy-lang/smithy-typescript/blob/main/packages/signature-v4/src/SignatureV4.ts)). The S3 presigner passes `expiresIn: 900` and then spreads caller `options`, so a caller `expiresIn` replaces 900.

There is no `ContentType` argument on `getSignedUrl`. Content type is an input of `PutObjectCommand` (`ContentType: "STRING_VALUE"` in the command's documented input example: [PutObjectCommand.ts](https://github.com/aws/aws-sdk-js-v3/blob/main/clients/client-s3/src/commands/PutObjectCommand.ts)). As shown above, that input becomes a header, and the S3 presigner leaves it unsigned unless `signableHeaders` includes `content-type`.

### Expiry limits

Query-auth page, `X-Amz-Expires`:

> Provides the time period, in seconds, for which the generated presigned URL is valid. For example, `86400` (24 hours). This value is an integer. The minimum value you can set is 1, and the maximum is 604800 (seven days). A presigned URL can be valid for a maximum of seven days because the signing key you use in signature calculation is valid for up to seven days.

Source: [sigv4-query-string-auth.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-query-string-auth.html).

User guide, "Who can create a presigned URL" ([using-presigned-url.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)):

> IAM user – Valid up to 7 days when you're using AWS Signature Version 4. [...] Temporary security credentials – Can't be valid for longer than the credentials themselves.

Same section:

> IAM role credentials – The presigned URL expires when the role session expires, even if you specify a longer expiration time.
> IAM role credentials used by Amazon EC2 instances – Valid for the duration of the role credentials (typically 6 hours).
> AWS Security Token Service credentials – Valid only for the duration of the temporary credentials.

> If you created a presigned URL using a temporary credential, the URL expires when the credential expires. [...] This is true even if the URL was created with a later expiration time.

FAQ on the same page: with STS `AssumeRole`, the URL expires when the role session ends, "which by default is 1 hour." Console-created URLs are 1 minute to 12 hours. CLI and SDKs can be set as high as 7 days ("Expiration time for presigned URLs").

The SigV4 signer rejects `expiresIn > 7 days` ([constants.ts](https://github.com/smithy-lang/smithy-typescript/blob/main/packages/signature-v4/src/constants.ts) sets `MAX_PRESIGNED_TTL = 60 * 60 * 24 * 7`). The error string is "Signature version 4 presigned URLs must have an expiration date less than one week in the future". The comparison is `>`, so 604800 is accepted and 604801 is rejected. Confirmed on 3.1188.0: `X-Amz-Expires=604800` was produced, and 604801 threw that error.

The signing-key lifetime is also stated outside the presigned-URL page ([sig-v4-header-based-auth.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sig-v4-header-based-auth.html), Task 2):

> The signature is valid for seven days after the specified date.

> Signing key is valid for up to seven days.

### Single PUT vs multipart, and the 5 GB limit

[Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html):

> With a single `PUT` operation, you can upload a single object up to 5 GB in size.

> Using the multipart upload API operation, you can upload a single large object, up to 50 TB in size.

> You can use a multipart upload for objects from 5 MB to 50 TB in size.

> You can send a `PUT` request to upload an object of up to 5 GB in a single operation.

A presigned `PutObject` is that single PUT. Multipart upload is a different set of API operations (`CreateMultipartUpload`, upload parts, `CompleteMultipartUpload`), described on [Uploading an object using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-upload-object.html). The service-quota page lists maximum part size 5 GB, minimum part size 5 MB (last part may be smaller), and maximum object size 48.828125 TB ([Amazon S3 endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/s3.html)). The user guide's "50 TB" and the quota table's "48.828125 Terabytes" are both official. This note does not reconcile the two numbers.

The SDK example that handles `EntityTooLarge` says objects larger than 5 GB need the console (160 GB max) or the multipart upload API (5 TB max) ([PutObject example](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/s3_example_s3_PutObject_section.html)). That example text says 5 TB. The upload user guide says 50 TB. Both are quoted as written.

`getSignedUrl` can sign commands other than `GetObject`. The README names `PutObjectCommand` as the example. This note did not find a user-guide page that walks through presigning `CreateMultipartUpload`, `UploadPart`, and `CompleteMultipartUpload`.

### Default checksum query params (SDK 3.1188.0)

`PutObject` installs the flexible checksum middleware with `requestChecksumRequired: false` (`_mw11` in `@aws-sdk/client-s3` `commandBuilder.js`). The checksum package default is `requestChecksumCalculation: "WHEN_SUPPORTED"`, and the default algorithm is `CRC32` (`@aws-sdk/checksums`, `flexible-checksums/constants.js`).

With that default, a `PutObject` presign that has no `Body` still added:

- `x-amz-sdk-checksum-algorithm=CRC32`
- `x-amz-checksum-crc32=AAAAAA==`

Those are `x-amz-*` headers, so they are hoisted into the query string and covered by the signature. `AAAAAA==` is the checksum the middleware computed for the empty presign body, not for the file the browser will send later.

Setting `new S3Client({ requestChecksumCalculation: "WHEN_REQUIRED" })` removed both checksum query params. The remaining query keys were `X-Amz-Algorithm`, `X-Amz-Content-Sha256` (`UNSIGNED-PAYLOAD`), `X-Amz-Credential`, `X-Amz-Date`, `X-Amz-Expires`, `X-Amz-Signature`, `X-Amz-SignedHeaders`, and `x-id`.

`x-id=PutObject` comes from the operation's HTTP binding in `clients/client-s3` (`/{Key+}?x-id=PutObject`). It is part of the signed query string. The upload troubleshooting note says to use the URL exactly as generated, without modifications.

## 2. Presigned POST

### What a browser POST is

[Browser-Based Uploads Using HTTP POST](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-UsingHTTPPOST.html):

> Amazon S3 supports HTTP POST requests so that users can upload content directly to Amazon S3.

The authenticated flow on that page is: create a security policy, create a signature of that policy, put both in an HTML form. Signature steps:

> 1. Create a policy using UTF-8 encoding.
> 2. Convert the UTF-8-encoded policy bytes to base64. The result is the `StringToSign`.
> 3. Create a signing key.
> 4. Use the signing key to sign the `StringToSign` using HMAC-SHA256 signing algorithm.

The form posts to the bucket URL, not to a query-signed object URL ([Creating an HTML form](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTForms.html)):

> `action` – The URL that processes the request, which must be set to the URL of the bucket. For example, if the name of your bucket is `examplebucket`, the URL is `http://examplebucket.s3.amazonaws.com/`.

> The key name is specified in a form field.

> `method` – The method must be POST.

> `enctype` – The enclosure type (`enctype`) must be set to multipart/form-data

The same page:

> The form data and boundaries (excluding the contents of the file) cannot exceed 20KB.

That 20 KB limit is the form fields and boundaries, not the file. The matching error is `MaxPostPreDataLengthExceededError`: "Your POST request fields preceding the upload file were too large." ([Error responses](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/ErrorResponses.html)).

### Policy document

[POST Policy](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html):

> The policy required for making authenticated requests using HTTP POST is a UTF-8 and base64-encoded document written in JavaScript Object Notation (JSON) that specifies conditions that the request must meet.

> The POST policy always contains the `expiration` and `conditions` elements.

Example:

```json
{ "expiration": "2007-12-01T12:00:00.000Z",
  "conditions": [
    {"acl": "public-read" },
    {"bucket": "johnsmith" },
    ["starts-with", "$key", "user/eric/"]
  ]
}
```

Expiration:

> The `expiration` element specifies the expiration date and time of the POST policy in ISO8601 GMT date format. For example, `2013-08-01T12:00:00.000Z` specifies that the POST policy is not valid after midnight GMT on August 1, 2013.

The base64 policy is the form field `policy` (field table, lowercase) and, in the worked example, `Policy`. See casing below. The signature of that base64 string is the form field `x-amz-signature` / `X-Amz-Signature`.

Form field table ([sigv4-HTTPPOSTForms.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTForms.html)):

> `policy` – The base64-encoded security policy that describes what is permitted in the request. [...] Required for authenticated requests.

> `x-amz-signature` – (AWS Signature Version 4) The HMAC-SHA256 hash of the security policy. This field is required if a policy document is included with the request.

### Which form fields must have a condition

This is the SigV4 list. It matches the expected exceptions and adds one more prefix.

[POST Policy, Conditions](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html):

> Each form field that you specify in a form (except `x-amz-signature`, `file`, `policy`, and field names that have an `x-ignore-` prefix) must appear in the list of conditions.

Exact exception list:

- `x-amz-signature`
- `file`
- `policy`
- any field name with an `x-ignore-` prefix

The same section:

> If your toolkit adds more form fields (for example, Flash adds `filename`), you must add them to the POST policy document. If you can control this functionality, prefix `x-ignore-` to the field so Amazon S3 ignores the feature

The Signature Version 2 page lists a different set: `AWSAccessKeyId`, `signature`, `file`, `policy`, and `x-ignore-` names ([HTTPPOSTForms.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/HTTPPOSTForms.html)). That list is for SigV2. SigV4 authenticated forms use `x-amz-algorithm`, `x-amz-credential`, `x-amz-date`, and `x-amz-signature` instead of `AWSAccessKeyId` and `signature`. Those `x-amz-algorithm`, `x-amz-credential`, and `x-amz-date` fields are **not** in the exception list, so they need conditions. The conditions table says `x-amz-credential` and `x-amz-date` are "required if a POST policy document is included with the request."

A field that is sent and has no matching condition is rejected by that rule. The error for a form that does not satisfy the policy is:

> `InvalidPolicyDocument` – The content of the form does not meet the conditions specified in the policy document. HTTP status code: 400 Bad Request

Source: [Error responses](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/ErrorResponses.html).

### A value that does not match its condition

Exact match ([POST Policy, Condition Matching](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html)):

> The form field value must match the value specified.

The sample conditions are described as requirements the request must meet, for example "Object ACL must be set to `public-read`." A value that fails the condition is `InvalidPolicyDocument`, quoted above.

This note did not find a separate sentence that says "if the client omits Content-Type while an `eq` condition exists, the upload is rejected" as distinct from sending a different value. The documented language is "must match" and, for the ACL example, "must be set." Both an omitted field and a different value fail those words. The error code does not split the two cases.

### Condition operators

From the same Condition Matching table:

Exact match, object form or `eq`:

```json
{"acl": "public-read"}
```

```json
["eq", "$acl", "public-read"]
```

Starts with:

```json
["starts-with", "$key", "user/user1/"]
```

Any value for a field (empty prefix):

```json
["starts-with", "$success_action_redirect", ""]
```

Range, and the only documented size range:

> For form fields that accept a range, separate the upper and lower limit with a comma. This example allows a file size from 1 to 10 MiB:

```json
["content-length-range", 1048576, 10485760]
```

Conditions table:

> `content-length-range` – The minimum and maximum allowable size for the uploaded content. This condition supports `content-length-range` condition match type.

`content-length-range` is not a form field. It is only a policy condition. It is not documented on the presigned URL pages. That is why a presigned PUT has no equivalent min-max operator.

Other documented condition elements on that page: `acl`, `bucket` (exact match only), `Cache-Control`, `Content-Type`, `Content-Disposition`, `Content-Encoding`, `Expires` (exact and starts-with), `key` (exact and starts-with), `success_action_redirect`, `redirect`, `success_action_status` (exact only), `x-amz-algorithm` (exact, value `AWS4-HMAC-SHA256`), `x-amz-credential` (exact), `x-amz-date` (exact), `x-amz-security-token`, `x-amz-meta-*`, and other `x-amz-*`.

`${filename}` is expanded before the policy is checked:

> all condition matching should be against the expanded form fields. [...] Your POST policy should be `["starts-with", "$key", "user/user1/"]` (do not enter `["starts-with", "$key", "user/user1/${filename}"]`).

### What `createPresignedPost` adds vs what the caller supplies

Options type from [createPresignedPost.ts](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/src/createPresignedPost.ts). There is no `ContentType` option.

```ts
export interface PresignedPostOptions {
  Bucket: string;
  Key: string;
  Conditions?: PolicyEntry[];
  Fields?: Fields; // Record<string, string>
  Expires?: number; // seconds
}

export interface PresignedPost {
  url: string;
  fields: Fields;
}
```

`Key` is a top-level option. It is not only a `Fields` entry. The implementation:

1. Starts `fields` with the caller `Fields`, then sets `bucket` to `Bucket`, then sets the signing fields below. Caller `Fields` cannot override those later keys if the names collide, because the signing fields are assigned after the spread.
2. Adds an exact condition `{ [name]: value }` for every key in that `fields` object. So a caller `Fields` entry is copied into the returned fields and is also enforced.
3. If `Key` ends with `${filename}`, adds `["starts-with", "$key", prefixBeforeFilename]`. Otherwise adds `{ key: Key }`.
4. Keeps every caller `Conditions` entry as well.
5. Builds the policy `{ expiration, conditions }`, base64-encodes it, and HMAC-SHA256-signs that base64 string.
6. Returns `url` from the S3 endpoint for `{ Bucket, Key }`, and fields that add `key`, `Policy`, and `X-Amz-Signature` after the policy is signed. `Policy` and `X-Amz-Signature` are therefore not given conditions, which matches the exception list.

Signing fields the SDK writes ([constants.ts](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/src/constants.ts)):

| Constant | Form field name | Value |
| --- | --- | --- |
| `ALGORITHM_QUERY_PARAM` | `X-Amz-Algorithm` | `AWS4-HMAC-SHA256` |
| `CREDENTIAL_QUERY_PARAM` | `X-Amz-Credential` | `accessKeyId/YYYYMMDD/region/s3/aws4_request` |
| `AMZ_DATE_QUERY_PARAM` | `X-Amz-Date` | `YYYYMMDDTHHMMSSZ` |
| `TOKEN_QUERY_PARAM` | `X-Amz-Security-Token` | only if `credentials.sessionToken` is set |
| `SIGNATURE_QUERY_PARAM` | `X-Amz-Signature` | hex HMAC |

`Expires` defaults to `3600` seconds. `expiration` is `now + Expires * 1000`, formatted as ISO 8601 with the milliseconds stripped (`2026-12-10T04:16:31Z` in the 3.1188.0 run with `Expires: 600`).

README, which matches the source on this point ([s3-presigned-post/README.md](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/README.md)):

> If you include a condition, you must specify the valid value in the `Fields` parameter as well. A value will not be added automatically to the fields dictionary according to the conditions.

The reverse is not in the README, but it is what the source does: every `Fields` entry gets an exact condition even if the caller did not list it in `Conditions`.

Condition type ([types.ts](https://github.com/aws/aws-sdk-js-v3/blob/main/packages/s3-presigned-post/src/types.ts)):

```ts
type EqualCondition = ["eq", string, string] | Record<string, string>;
type StartsWithCondition = ["starts-with", string, string];
type ContentLengthRangeCondition = ["content-length-range", number, number];
export type Conditions = EqualCondition | StartsWithCondition | ContentLengthRangeCondition;
```

### Content-Type on a POST

To require a type, put a condition on `Content-Type`. Exact forms from the operator table, applied to this header:

```json
{ "Content-Type": "image/jpeg" }
```

```json
["eq", "$Content-Type", "image/jpeg"]
```

The worked example uses a prefix instead ([sigv4-post-example.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-post-example.html)):

```json
["starts-with", "$Content-Type", "image/"]
```

and describes it as "The object must be an image file."

If the caller passes `Fields: { "Content-Type": "image/jpeg" }`, the 3.1188.0 run returned that key in `fields` and added `{ "Content-Type": "image/jpeg" }` to the policy. An extra caller condition `["eq", "$Content-Type", "image/jpeg"]` was kept as well, so the policy contained both. The README says `Fields` values must meet `Conditions`. Two exact conditions that disagree cannot both match.

Putting `Content-Type` only in `Conditions`, and not in `Fields`, does not add a form field. The browser would have to send the same value itself. Putting it in `Fields` is what makes the returned form fields carry the value the policy already requires.

### Returned field names and casing

S3's field table uses lowercase names: `policy`, `x-amz-algorithm`, `x-amz-credential`, `x-amz-date`, `x-amz-signature`, `key`, `file`. `Content-Type` is written with that capitalization in the same table.

The worked example form uses mixed case, and then says the names are case insensitive ([sigv4-post-example.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-post-example.html)):

```html
<input type="hidden" name="Policy" value="..."/>
<input type="hidden" name="X-Amz-Signature" value="..."/>
<input type="file" name="file"/>
```

> The post parameters are case insensitive. For example, you can specify `x-amz-signature` or `X-Amz-Signature`.

The example policy uses lowercase condition keys (`x-amz-credential`, `x-amz-algorithm`, `x-amz-date`) while the form inputs use `X-Amz-Credential`, `X-Amz-Algorithm`, and `X-Amz-Date`. The page presents that pair as the working example.

What `@aws-sdk/s3-presigned-post` 3.1188.0 actually returns, with a session token and `Fields: { "Content-Type": "image/jpeg" }`:

```text
Content-Type
bucket
X-Amz-Algorithm
X-Amz-Credential
X-Amz-Date
X-Amz-Security-Token
key
Policy
X-Amz-Signature
```

Without a session token, `X-Amz-Security-Token` is absent. `Policy` is capital P. The signature field is `X-Amz-Signature`, not `signature` and not lowercase `x-amz-signature`. `key` is lowercase. Caller `Fields` keys keep the caller's spelling (`Content-Type`).

The package README's HTML sample still shows SigV2 names (`AWSAccessKeyId`, `policy`, `signature`). Those are not the keys `createPresignedPost` returns. The README's Node `FormData` sample is the one that matches the implementation: append every returned `fields` entry, then append `file`.

The official HTML example does not include a `bucket` input. The bucket is the form `action`. The JS SDK still returns a `bucket` field and an exact `{ "bucket": "<Bucket>" }` condition. If the client sends that field, it has to match. This note did not find an S3 sentence that says the `bucket` form field itself is required. The AWS example form works from the bucket URL plus a `bucket` condition in the policy.

### `file` must be last

Field table ([sigv4-HTTPPOSTForms.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTForms.html)):

> `file` – File or text content. The file or content must be the last field in the form. You cannot upload more than one file at a time.

The example form places `file` after `Policy` and `X-Amz-Signature`, then a submit button, with this comment ([sigv4-post-example.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-post-example.html)):

```html
File:
<input type="file" name="file" /> <br />
<!-- The elements after this will be ignored -->
<input type="submit" name="submit" value="Upload to Amazon S3" />
```

The SigV2 field table says the same rule more explicitly: "Any fields below it are ignored." The SigV4 error `UserKeyMustBeSpecified` is: "The bucket POST request must contain the specified field name. If it is specified, check the order of the fields." `IncorrectNumberOfFilesInPostRequest`: "POST requires exactly one file upload per request."

### `success_action_status` and `success_action_redirect`

[sigv4-HTTPPOSTForms.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTForms.html):

> `success_action_redirect` – The URL to which the client is redirected upon successful upload. If `success_action_redirect` is not specified, or Amazon S3 cannot interpret the URL, Amazon S3 returns the empty document type that is specified in the `success_action_status` field. If the upload fails, Amazon S3 returns an error and does not redirect the user to another URL.

> `success_action_status` – [...] Valid values are `200`, `201`, or `204` (default). If the value is set to 200 or 204, Amazon S3 returns an empty document with the specified status code. If the value is set to 201, Amazon S3 returns an XML document with a 201 status code. [...] If the value is not set or is invalid, Amazon S3 returns an empty document with a 204 status code.

Both need policy conditions if the form sends them. `success_action_status` supports exact match only. `success_action_redirect` supports exact and `starts-with`.

### Policy expiration vs signature expiry

These are different clocks.

- Presigned PUT: `X-Amz-Expires` is a number of seconds, max 604800, and temporary credentials can end the URL sooner. Documented on the presigned URL pages quoted in section 1.
- Presigned POST: the policy `expiration` is an absolute ISO 8601 time. The SDK sets it from `Expires` seconds. The signature is the HMAC of the base64 policy, so that timestamp is inside the signed document. There is no `X-Amz-Expires` on the POST.

The POST policy page does not say that `expiration` is capped at 7 days. The 7-day limit is stated for the SigV4 signing key and for presigned-URL `X-Amz-Expires` (quotes in section 1). POST uses that same signing key (HMAC-SHA256 of the base64 policy, date taken from `x-amz-date`). This note did not find a POST-specific sentence that S3 rejects a policy whose `expiration` is more than 7 days after `x-amz-date`.

The presigned URL pages say a temporary credential ends the URL when the credential ends. The POST form page says `x-amz-security-token` is how session credentials are sent. It does not repeat the "whichever expires first" rule. `ExpiredToken` ("The provided token has expired") is a general S3 error, not a POST-only one.

## 3. SDK option and return shapes

### `@aws-sdk/s3-presigned-post`

```ts
createPresignedPost(
  client: S3Client,
  {
    Bucket,          // required string, also an exact { bucket } condition and a "bucket" field
    Key,             // required string, top-level. Exact { key } condition, or starts-with if Key ends with ${filename}
    Conditions?,     // optional. Not copied into fields. Included in the policy as given.
    Fields?,         // optional Record<string, string>. Copied into returned fields. Each entry also becomes an exact condition.
    Expires?,        // optional seconds, default 3600. Policy expiration = now + Expires.
  }
): Promise<{ url: string, fields: Record<string, string> }>
```

No `ContentType` property. Use `Fields: { "Content-Type": "..." }`.

`url` is the bucket endpoint. 3.1188.0 returned `https://examplebucket.s3.us-east-1.amazonaws.com/` for bucket `examplebucket` in `us-east-1`. The key was not in the URL path.

`fields` keys, in insertion order from the source:

`...caller Fields`, `bucket`, `X-Amz-Algorithm`, `X-Amz-Credential`, `X-Amz-Date`, `X-Amz-Security-Token` if a session token exists, `key`, `Policy`, `X-Amz-Signature`.

### `@aws-sdk/s3-request-presigner`

```ts
getSignedUrl(
  client,
  new PutObjectCommand({
    Bucket,
    Key,
    ContentType?,    // header. Unsigned unless signableHeaders contains "content-type"
    ContentLength?,  // header. Signed as that exact byte length when the serializer sets it
  }),
  {
    expiresIn?,            // seconds, default 900, max 604800
    signableHeaders?,      // Set of lowercase names to force-include
    unsignableHeaders?,    // Set. "content-type" is added by the S3 presigner
    hoistableHeaders?,
    unhoistableHeaders?,
    signingDate?,
    signingRegion?,
    signingService?,
  }
): Promise<string>
```

The return value is the URL string, not `{ url, fields }`.

Official docs package page for the POST helper: https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-s3-presigned-post/

## 4. Comparison

| | Presigned PUT | Presigned POST |
| --- | --- | --- |
| Size limit the caller can set | No range operator. Optional signed `Content-Length` is one exact byte count. Single PUT object max is 5 GB. | `["content-length-range", min, max]` in the policy. A separate POST object-size maximum was not found. Form fields before the file, excluding the file, max 20 KB. |
| Content-Type | SigV4 can sign the exact header. JS SDK v3 leaves it unsigned unless `signableHeaders` has `content-type`. Boto3's user-guide sample does sign it. | Policy condition (`eq`, object form, or `starts-with`). `Fields["Content-Type"]` is returned to the form and also becomes an exact condition. |
| Client request | `PUT` the raw bytes to the presigned URL. User-guide curl: `curl -X PUT -T file -H "Content-Type: ..." "url"`. | `multipart/form-data` POST to the bucket URL. Append every returned field, then `file` last. |
| Where the signature lives | Query string `X-Amz-Signature` over method, path, query, and signed headers. Body hash is `UNSIGNED-PAYLOAD`. | Form field `X-Amz-Signature` (case insensitive) over the base64 policy. |
| Expiry | `X-Amz-Expires` seconds, 1 to 604800, also cut by temporary credentials. SDK default 900. | Policy `expiration` ISO 8601. SDK `Expires` seconds, default 3600. 7-day cap is documented for the signing key and for presigned URLs, not restated on the POST policy page. |
| Large files | One presigned `PutObject` is a single PUT (5 GB). Larger objects use multipart upload (user guide: 5 MB to 50 TB). A presigned multipart walkthrough was not found. | One POST, one file. Same multipart APIs exist for large objects. This note did not find a POST-policy way to perform multipart upload. |
| When the documented constraints point here | The browser can `PUT` bytes to a URL, and an exact key plus any signed headers is enough. | The upload must enforce a size range, a key prefix, or other form conditions, and the browser can submit a form. |

## 5. Documented gotchas

- POST goes to the bucket URL (`https://<bucket>.s3.<region>.amazonaws.com/` or the virtual-hosted form in the HTML docs). It is not a presigned PUT URL. The key is a form field. ([sigv4-HTTPPOSTForms.html](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTForms.html))
- `file` is the last form field. Fields after it are ignored in the example. One file per POST.
- Extra form fields need conditions, except `x-amz-signature`, `file`, `policy`, and `x-ignore-*`.
- POST field names in the docs are case insensitive (`x-amz-signature` and `X-Amz-Signature`). The JS SDK returns `Policy`, `X-Amz-Algorithm`, `X-Amz-Credential`, `X-Amz-Date`, `X-Amz-Signature`, and `key`.
- The presigned PUT URL must be used unchanged. With client-s3 3.1188.0 that includes `x-id=PutObject` and, unless `requestChecksumCalculation` is `WHEN_REQUIRED`, checksum query params computed from the empty presign body.
- JS SDK v3 does not sign `Content-Type` on `getSignedUrl` unless `signableHeaders` includes `content-type`. Passing `ContentType` on `PutObjectCommand` is not enough.
- Signing `Content-Length` fixes one size. It does not create a range.
- CORS, if the browser calls S3 from another origin. [Elements of a CORS configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html): `AllowedMethods` can be GET, PUT, POST, DELETE, HEAD. `AllowedHeaders` is matched against `Access-Control-Request-Headers` (each entry can contain one `*`). `ExposeHeaders` names response headers script can read. The first matching rule is used ([cors.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html)). The example on the elements page allows `PUT`, `POST`, and `DELETE` from one origin with `AllowedHeaders: ["*"]`. The JS SDK v3 CORS page says the configuration lets the browser send the request and does not grant IAM permission, and that reading `ETag` from a PUT or multipart upload requires `ETag` in `ExposeHeaders` ([cors.html, SDK](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/cors.html)).

## 6. Claims that were not verified

- An official sentence that presigned URLs cannot limit upload size the way POST policies do. The size conclusion in this note is from the absence of a range operator on the presigned-URL pages, plus `Content-Length` being one exact header value. See section 1.
- A documented maximum object size for browser POST, such as 5 GB. 5 GB is documented for a single PUT. `EntityTooLarge` says the upload exceeds "the maximum allowed object size" and points at the quotas page, which does not list a separate POST maximum.
- A POST policy page statement that `expiration` cannot be more than 7 days after `x-amz-date`. The 7-day rule is documented for the SigV4 signing key and for `X-Amz-Expires`.
- A POST policy page statement that session credentials shorten the policy the same way they shorten a presigned URL.
- A user-guide procedure for presigning each multipart upload operation.
- A sentence that specifically says an omitted `Content-Type` fails an `eq` condition, separate from a mismatched value. The docs say the value must match and the sample ACL "must be set."
- Whether S3 requires the `bucket` form field that the JS SDK adds. The official HTML example does not include that input.
