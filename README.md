# Blood AWS Credentials

Parse a supplied [Amazon ECS task-role response](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html), decide when to refresh and stop issuing keys at expiration. Pure Blood 0.0.24 with no dependency, FFI or host capability grants.

The caller provides the response and the current time. This library never queries a metadata service, reads the environment or contacts AWS.

## Install

```sh
blood pkg add github:maplepreneur/blood_aws_credentials@v0.0.1
blood pkg why blood_aws_credentials
```

## Try a rotation

The [example consumer](example/rotation_tests.blood) uses fictional values and has no host capabilities. Run `blood test example/rotation_tests.blood` in this checkout.

```blood
let body = r#"{"AccessKeyId":"EXAMPLE1","SecretAccessKey":"fictional","Token":"first","Expiration":"2026-12-01T12:00:00Z"}"#
let now = std.time.parse_rfc3339("2026-12-01T11:56:00Z")?
let session = blood_aws_credentials.parse_ecs(body, now)?
assert session.status(now) == .Refresh
let next = body.replace("12:00:00Z", "18:00:00Z").replace("first", "second")
session.refresh(next, now)?
assert session.status(now) == .Current
let keys = session.keys(now)?
assert keys.session_token == "second"
```

Use a fresh, trusted `std.time.Timestamp` at each operation. Pass `keys.access_key`, `keys.secret_key` and `keys.session_token` to the signer for one request. Discard that copy immediately. An already returned copy cannot be revoked by this package.

| Status | Meaning |
| --- | --- |
| `.Current` | More than five minutes remain. |
| `.Refresh` | Five minutes or less remain. Request a replacement with enough time to finish the operation. |
| `.Expired` | Expiration has been reached. `session.keys(now)` fails with `.Expired`. |

The five-minute lead is a package policy. Refresh performs one local validation and no retries. The caller coordinates concurrent refreshes, bounded retry delays and any stricter request lifetime. On failure the original session keeps its original deadline. A successful refresh requires a strictly later expiry and the same `RoleArn` value. An omitted role defaults to an empty string. The caller must authenticate the source, bind the correct task identity and isolate sessions. A matching role string alone cannot establish trust.

## Input and diagnostics

The input must be a JSON object no larger than 16 KiB. The four fields in the example are required strings. Expiration must be a future RFC 3339 timestamp. Access key IDs use ASCII letters and digits up to 128 bytes. Secret keys and session tokens use visible ASCII without spaces up to 512 and 8,192 bytes respectively. A nonempty role value is limited to 2,048 visible ASCII bytes. These are local input limits. Additional metadata is ignored. Repeated recognized fields fail.

Errors contain only a category. The parser can return `.TooLarge`, `.InvalidResponse`, `.InvalidExpiration` or `.Expired`. Refresh can also return `.RoleChanged` or `.StaleRefresh`. Formatting either the session or the keys with `std.Show` yields `<redacted>`. Never log the raw document, individual fields or signed requests. Redaction does not erase memory.

## Verify

```sh
blood check --frozen
blood lint
blood test
blood test --engine native
```

All fixtures run offline. Live integration, provider discovery, signature generation and clock synchronization remain responsibilities of the host. To remove the dependency, replace its callers and run `blood pkg remove blood_aws_credentials`.
