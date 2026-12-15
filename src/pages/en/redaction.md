---
title: Sensitive Data Redaction
description: Replace credentials, tokens and card numbers in dissected traffic with [REDACTED] on the Worker, before anything is stored, streamed or shown.
layout: ../../layouts/MainLayout.astro
---

**Kubeshark can redact sensitive values, such as credentials, tokens and payment card numbers, from dissected traffic before it is stored or leaves the node.**

Redaction runs inside the Worker, right after a message is dissected and before it is written anywhere. Everything downstream receives the redacted record: the capture database, the stream to the Hub, the dashboard, [MCP](/en/mcp) clients, scripts and hooks, and exports. The original values never leave the node in dissected form.

Traffic dissected later from a [snapshot](/en/v2/traffic_snapshots) is processed by a dissection job that the Hub starts. Snapshot redaction has its own switch, and with it on, that job redacts its entries the same way before writing them.

## Enabling Redaction

Redaction is off by default and is controlled by three Helm values:

```yaml
tap:
  redaction:
    realtime:
      enabled: true    # Redact real-time indexing on the Workers
    snapshot:
      enabled: true    # Redact delayed indexing of snapshots
    maxScanSize: 2Mi   # Per-entry scan budget
```

| Setting | Default | Description |
|---------|---------|-------------|
| `tap.redaction.realtime.enabled` | `false` | Redact entries produced by [real-time indexing](/en/v2/l7_api_dissection) before the Worker stores or streams them |
| `tap.redaction.snapshot.enabled` | `false` | Redact entries produced by [delayed indexing](/en/v2/l7_api_dissection#delayed-indexing) of a snapshot |
| `tap.redaction.maxScanSize` | `2Mi` | Bytes examined per entry. A text, JSON or form body that does not fit in the remaining budget is replaced as a whole with `[REDACTED]` |

The two switches are independent:

| `realtime` | `snapshot` | Result |
|:---:|:---:|---|
| off | off | No redaction |
| on | off | Live traffic and everything derived from it is redacted; snapshot dissection results are not |
| off | on | Live traffic is not redacted; snapshot dissection results are |
| on | on | Both are redacted |

Redaction is configured through Helm only. There is no dashboard toggle and no runtime API, so the setting is recorded in the release history and cannot be switched off by a dashboard user. Changing it is a `helm upgrade`: a change to the real-time settings restarts the Workers, and a change to the snapshot settings restarts the Hub, which passes them to every snapshot dissection job it starts. Entries captured before redaction was enabled stay as they were stored.

When either switch is on, the install notes printed by Helm state which parts are redacted and warn about packet data, which is not (see [What Is Not Redacted](#what-is-not-redacted)).

## What Is Redacted

### Sensitive Keys

A value is replaced with `[REDACTED]` when its key is one of:

```
authorization  proxy-authorization  cookie  set-cookie  x-api-key  x-auth-token
password  passwd  token  access_token  refresh_token  secret  client_secret
api_key  apikey  ssn  card_number  cvv  pin  private_key
```

Key matching ignores case, `-` and `_`, so `X-API-Key`, `apiKey` and `api_key` all match. A key must match exactly: `pinned`, `tokenizer` or `secret_name` do not match.

Keys are matched in:

- HTTP request and response headers
- URL query parameters and fragment parameters
- Form fields, both `application/x-www-form-urlencoded` and `multipart/form-data`
- JSON object keys at any depth, including keys written with escape sequences

**Every cookie value is redacted**, whatever the cookie's name. The raw `Cookie` and `Set-Cookie` headers are on the key list and are replaced whole. In the parsed cookie list, cookie names are kept, and paths and domains are scanned like URLs and other text.

The password in a URL's user information (`https://user:password@host/`) is always replaced with `[REDACTED]`.

### Card Numbers and JWTs

Two detectors scan the remaining text: header values, URLs and paths, query and form values, and text and JSON bodies.

- **Payment card numbers** are validated with the Luhn check and the issuer's number ranges and lengths (Visa, Mastercard, American Express, Discover, JCB, Diners Club, UnionPay). All digits except the last four are masked, keeping separators: `**** **** **** 1111`. Numbers that fail validation are left unchanged.
- **JSON Web Tokens** are recognized by their structure, and the header and payload must decode to JSON objects. The whole token is replaced with `[REDACTED]`, wherever it appears and under any key.

### Protocols

| Protocol | What is redacted |
|----------|------------------|
| HTTP/1.x, HTTP/2, gRPC, GraphQL | Headers, cookies, URL, query and fragment parameters, form fields, and text and JSON bodies as described above. gRPC metadata is redacted like HTTP headers |
| WebSocket | Text frames, scanned as JSON or text. Fragmented and compressed text frames are replaced with `[REDACTED]` |
| LDAP | Bind request passwords |
| Kafka | SASL authentication data |
| Redis | Arguments of `AUTH`, and of `HELLO` when it carries credentials |
| AMQP | The `Connection.Start-Ok` response, which carries credentials |

On every protocol, the error message attached to an entry that failed to parse is replaced with `[REDACTED]`, because parser errors can echo the bytes they rejected. The error type is kept.

### Bodies and the Scan Budget

Headers, URLs and cookies are always scanned.

Bodies are scanned only while they fit in the per-entry budget, `tap.redaction.maxScanSize` (`2Mi` by default), and multipart form parts count against it like bodies. A text, JSON or form body that does not fit is replaced entirely with `[REDACTED]`, and the rest of the entry is kept.

Some bodies are replaced entirely because they cannot be scanned safely:

- request bodies with a `Content-Encoding` other than `identity`
- response bodies compressed with anything other than gzip or deflate, such as `br` or `zstd` (gzip and deflate responses are decompressed during dissection and scanned)
- JSON bodies that are malformed or truncated

Binary bodies are stored unchanged, whatever their size: images, audio, video, fonts, `application/octet-stream`, gRPC and protobuf messages, archives and PDF documents, and bodies without a text content type whose content is not plain text.

### Failure Handling

If redaction fails for an entry, the entry is dropped and is not stored or streamed anywhere. A partially redacted entry is never written. Dropped entries are logged at error level (rate-limited) and counted in the `dropped` outcome of the [metric](#monitoring).

## How Redacted Data Looks

Redacted entries look the same in the dashboard, in MCP results and in snapshot views:

- `[REDACTED]` in place of the value, with the header, cookie, parameter or JSON key name kept
- JSON bodies remain valid JSON, with `"[REDACTED]"` as the string value
- card numbers keep their last four digits: `**** **** **** 1111`

[Display filters](/en/v2/kfl2) see the redacted record. Filtering by a secret value does not match, and the sentinel can be filtered on directly:

```
http && request.headers.exists(k, request.headers[k] == "[REDACTED]")
```

Scripts and hooks receive the redacted entry as well.

## What Is Not Redacted

Redaction applies to dissected records. Packet data is written as captured:

- **Connection and flow PCAPs.** The PCAPs shown in the [L4 to L7 & PCAP Viewer](/en/v2/l4_to_l7) and their downloads contain the original packets.
- **Raw capture.** [Raw capture](/en/v2/raw_capture) files, including TLS-decrypted traffic, and the PCAP files inside snapshots and their downloads.

Also not redacted:

- binary bodies, as listed above
- WebSocket binary frames
- XML element names (XML bodies are scanned only by the card number and JWT detectors)
- payloads of other protocols beyond the credential fields listed above, for example Kafka records, AMQP message bodies, Redis values, SQL statements and MongoDB documents
- traffic captured before redaction was enabled

### Hardened Profile

Treat raw capture, snapshots and PCAP downloads as sensitive data whenever they are enabled. To keep packet data out of storage entirely, turn off raw capture and the L4 connection and flow records that carry PCAPs:

```yaml
tap:
  redaction:
    realtime:
      enabled: true
  capture:
    raw:
      enabled: false
  enabledDissectors:   # The default list without tcp-flow, udp-flow, tcp-conn and udp-conn
    - amqp
    - dns
    - http
    - icmp
    - kafka
    - mongodb
    - mysql
    - postgresql
    - redis
    - ws
    - tlsx
    - ldap
    - radius
    - diameter
```

This profile gives up snapshots, delayed indexing, PCAP downloads and the L4 connection and flow views. L7 entries are still captured and redacted.

Restart the Workers after switching to this profile. A `helm upgrade` restarts them only when their own settings change, and connections they were already tracking keep their connection and flow records and PCAPs:

```shell
kubectl rollout restart daemonset/kubeshark-worker-daemon-set -n <kubeshark-namespace>
```

## Monitoring

**Startup log.** When redaction is on, each Worker's `sniffer` container logs a warning-level line at startup, so it is visible at the default log level:

```
WRN > Sensitive-data redaction enabled; flow pcaps and raw capture are not redacted maxScanBytes=2097152 ruleSet="v1 (19 keys, PAN, JWT)"
```

The rule set counts 19 keys because `api_key` and `apikey` are the same key after normalization.

**Metric.** Each Worker exposes a counter on its [metrics port](/en/metrics):

| Metric | Type | Description |
|--------|------|-------------|
| `kubeshark_redaction_entries_total{outcome="clean"}` | Counter | Entries kept unchanged |
| `kubeshark_redaction_entries_total{outcome="redacted"}` | Counter | Entries kept with at least one value replaced |
| `kubeshark_redaction_entries_total{outcome="dropped"}` | Counter | Entries not stored because redaction failed |

**Snapshot dissection.** The dissection job has no metrics port. It logs the startup line and, when it finishes, a `Redaction summary` line with the `clean`, `redacted` and `dropped` counts.

## Troubleshooting

| Symptom | Explanation |
|---------|-------------|
| A large body shows only `[REDACTED]` | The body did not fit in the scan budget, or it is compressed in a way that cannot be scanned. Raise `tap.redaction.maxScanSize` if large text bodies must stay readable |
| Fewer entries than expected | Check the `dropped` outcome of `kubeshark_redaction_entries_total` and the Worker log for `Redaction failed, entry dropped` |
| A PCAP download shows original values | PCAPs contain packets, which are not redacted. See the [Hardened Profile](#hardened-profile) |
| Older entries or snapshots show original values | Entries captured before redaction was enabled are not rewritten |
| A filter on a secret value matches nothing | Expected: the stored value is `[REDACTED]` |
| Scripts or hooks see `[REDACTED]` | Expected: scripts and hooks receive the redacted entry |
| Snapshot dissection fails right after enabling `snapshot` redaction | The dissection job runs the Worker image. A Worker image that does not support redaction, pinned with `tap.docker.overrideTag.worker` or `tap.docker.overrideImage.worker`, rejects the redaction flags. Use a matching Worker image or turn the switch off |

## Display-Time Redaction with Scripts

Kubeshark also ships a `Redact Sensitive Data` script template. The script replaces the values of a longer list of headers and JSON keys with `[redacted]` in the traffic sent from the Workers to the dashboard, and only while it runs. It does not change what the Workers store, so the original values remain in the capture database, in snapshots and in MCP results. It also writes each masked field to the script console, with the first and last two characters of the original value.

Scripting is off by default. To run the template at every start, enable [scripting](/en/helm_reference#scripting) and activate it by name:

```yaml
scripting:
  enabled: true
  active:
    - Redact Sensitive Data
```

With scripting enabled, the template can also be started from the dashboard's scripting examples.

Use the Helm settings above when sensitive values must not be stored. The script is useful on top of them to hide additional fields from viewers, since it can be customized and its key list can be extended.
