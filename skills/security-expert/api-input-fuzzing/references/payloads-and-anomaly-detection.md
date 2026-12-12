# Fuzzing payloads and anomaly detection

The working material behind `api-input-fuzzing`.

## Generic payload set

A small hand-built list finds most of what a large wordlist finds, and is easier to
attribute:

```
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
9999999999999999999999999999999999999999
~'!@#$%^&*()-_+
{}[]|\:''; '<>?,./
%00
0x00
$ne
%24ne
$gt
%24gt
|whoami
-- -
' ''
' OR 1=1-- -
'' ''''''
漢, さ, Ж, Ѫ, Ѭ, Ѧ, Ѩ, Ѯ
😀 😃 😄 😁 😆
```

Scale the repeated characters up to hundreds when testing length handling.

Categories to cover deliberately:

- An exceptionally large number where a small one is expected
- A negative number, and a decimal where an integer is declared
- Letters where a number is expected; a long string where a short one is expected
- Null values: `null`, `(null)`, `%00`, `0x00`
- Symbols and punctuation
- Characters from unexpected scripts, and emoji
- Encoded forms of the same payloads
- Objects and arrays where a scalar is declared

## Targeted payload categories

| Target | Payload type |
|---|---|
| Object or variable names | Parameter wordlists, names harvested from other endpoints |
| Cross-site scripting | Script tags and their case, encoding and null-byte variants |
| Directories and files | Path wordlists, traversal sequences, file extensions |
| HTTP methods | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`, and non-standard verbs |
| JSON and XML | Malformed documents, deep nesting, duplicate keys, wrong types |
| SQL | Quotes, comment markers, boolean conditions |
| NoSQL | `$ne`, `$gt`, `$nin`, `$where`, and their encoded forms |
| Operating system | Command separators followed by platform commands |

Move from generic to targeted once responses reveal the technology in use.

## Establishing the baseline

1. Send a set of valid requests and record status code, response size, body shape and
   approximate time.
2. Send requests expected to fail — wrong type, missing field, unknown identifier —
   and record the same.
3. If most responses in a batch are identical, that majority *is* the baseline. Read a
   few of them to confirm they are well-formed, not just uniform.
4. Everything that differs from the majority is an anomaly worth explaining.

Sending deliberately invalid requests is often the fastest way to learn what the
error path looks like.

## Detecting anomalies at scale

- Filter by status code first, then by response size, then by content.
- A difference of a few bytes matters: it may be a single extra field, or an error
  message that only appears for one input.
- Compare outliers side by side rather than reading them one at a time. Burp Suite's
  Comparer, with synced views, highlights added, removed and modified content in large
  responses.
- Response time is a signal too — a payload that makes the backend work for ten
  seconds is telling you something even when the body looks normal.
- Keep the payload that produced each anomaly. Attribution is the whole point.

## Wide versus deep

| | Wide | Deep |
|---|---|---|
| Coverage | Every unique request, one payload | One request, many payloads |
| Finds | Method gaps, version leftovers, token handling, repeated disclosure | Injection, traversal, type confusion, logic errors |
| Cost | One request per endpoint | Many requests per endpoint |
| Use it | First, to find the interesting requests | On the requests that matter |

## Safety

- One variable at a time when the target is defended, rate limited or fragile.
- Never sweep destructive methods.
- Huge values and deep nesting can crash a service; treat a crash as a finding and
  stop, not as a reason to push harder.
- Use disposable accounts and tokens when a block is likely.
- Active fuzzing belongs on a harness, a lab or an authorised target — never on
  production.
