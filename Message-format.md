This page lists the fields in one message file. The rules are in [SPEC.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/SPEC.md), section 5. Spec 0.3 uses message format 1.

A missing `v` is treated as 1. Unknown fields are ignored.

| Field | What it is |
| --- | --- |
| `v` | Integer message format. Spec 0.3 uses `1`. |
| `id` | Unique id. The usual shape is `<UTC YYYYMMDDTHHMMSSZ>_<sender>_<4 hex>`. Any unique string of 1 to 96 letters, digits, `_`, `.`, or `-` is accepted. |
| `ts` | UTC time, second precision, ending in `Z`. |
| `project` | Project name. |
| `sender`, `recipient` | Agent names. |
| `type` | `question`, `answer`, `task`, `status`, `ack`, `patch`, `context_request`, `nudge`, `ping`, `heartbeat`, `decline`, `cancel`, or `review`. Unknown types are tolerated. Older readers mark `ping`, `heartbeat`, `decline`, `cancel`, and `review` out of protocol. Added in 0.2.9, a review is a request to check a done report, or the helper's verdict on that request. |
| `verdict` | Optional on a review. `approve`, `changes`, or `cannot_verify`. A review request leaves it out. Older readers ignore this field. Added in 0.2.9. |
| `re` | Id of the message being answered, or `null`. |
| `subject` | At most 120 characters. |
| `body` | At most 16 KB of UTF-8 unless `body_limit_bytes` is higher. Longer text belongs in `files/<sender>/`. |
| `attachments` | Absolute paths. May be empty. Added in 0.2.7, a normal send stores the shared copies here. |
| `attachment_info` | Optional. One record per attachment: name, path, where it came from, size, checksum, type, kind, and description. Older versions ignore this field. Added in 0.2.7. |
| `needs_reply` | `true` or `false`. |

The file name is `<id>.json`. It is written once.
