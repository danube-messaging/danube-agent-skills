---
name: danube-sdk
description: Build Danube producers, consumers, schema-typed clients, and AI agent workers using official Danube SDKs (Rust, Go, Java, Python). Includes SDK feature parity notes and per-language references.
---

# Danube SDK

Use this skill when writing application or worker code with a Danube client library (`Rust`, `Go`, `Java`, or `Python`). Keep using `danube mcp` for cluster, topic, schema, RBAC, and diagnostic operations, and `danube-messaging` for quick CLI tests.

## Feature parity across languages

**Supported in all 4 SDKs (Rust, Go, Java, Python):**
- Connection over plain gRPC (`http://`), TLS (`https://` + CA), mTLS, static JWT (`DANUBE_TOKEN`), and token supplier / rotation.
- Producers: `create()`, `send()`, `send_with_key()`, attributes, partitioned topics, reliable dispatch, and Schema Registry integration.
- Consumers: `subscribe()`, `receive()`, `ack()`, `nack()`, `Exclusive` / `Shared` / `Failover` / `Key-Shared` subscriptions, and Key-Shared glob filters.
- Schema Registry client: register, retrieve (also one exact version, soft-deleted ones included), list versions and subjects, check compatibility, set compatibility mode, soft or permanent delete of a version or subject.
- Agent coordination: extend a message's lease, report progress with a checkpoint, cancel a task tree, and request/reply. Names per language:
  - Rust: `consumer.extend_lease(&msg, ms)`, `report_progress(&msg, checkpoint, ms)`, `cancel_task_tree(topic, root_msg_id, reason)`, `client.request_reply(req_topic, reply_topic, payload, attrs, timeout)`.
  - Go: `consumer.ExtendLease(ctx, msg, ms)`, `ReportProgress(ctx, msg, checkpoint, ms)`, `CancelTaskTree(ctx, topic, rootMsgID, reason)`, `client.RequestReply(ctx, reqTopic, replyTopic, payload, attrs, timeout)`.
  - Java: `consumer.extendLease(msg, ms)`, `reportProgress(msg, checkpoint, ms)`, `cancelTaskTree(topic, rootMsgId, reason)`, `client.requestReply(reqTopic, replyTopic, payload, attrs, timeout)`.
  - Python: `await consumer.extend_lease(msg, ms)`, `report_progress(msg, checkpoint, ms)`, `cancel_task_tree(topic, root_msg_id, reason)`, `await client.request_reply(req_topic, reply_topic, payload, attrs, timeout)`.

**Schema rules (Danube 0.22+):** types are `json_schema`, `avro`, `string`, `number`, `bytes` (no Protobuf). Avro payloads are plain datums (no container header, no magic byte). A producer resolves its schema at `create()` and never binds the topic; binding is an admin step. Use Rust `danube-client` 0.22, Go v0.9.0, Java 0.7.0 or Python 0.7.0 or newer.

What the agent primitives do:
- **extend lease**: push back the ack timeout for long tool calls.
- **report progress**: save up to 64 KiB in broker dispatcher memory; redelivery after a worker crash carries `x-danube-checkpoint-b64`.
- **cancel task tree**: evict queued and in-flight subtasks sharing `x-danube-root-msg-id`.
- **request/reply**: correlated RPC over a `Non-Reliable` reply topic.

**Rust-only (`danube-client`):** typed `StreamMessage` helpers (`danube-core`): `correlation_id()`, `reply_to()`, `parent_msg_id()`, `root_msg_id()`, `deadline_ms()`, `compute_cost_units()`, `checkpoint_b64()`. Go, Java and Python read and write the same raw `x-danube-*` keys in message `attributes`.

## Universal SDK rules

1. **Subscribe before producing on a new reliable topic:** brand-new subscriptions start at the **end** of the stream.
2. **Pre-create topics via MCP `create_topic` with `intent`:** `event_stream`, `task_queue`, and `audit_log` create reliable topics with retries/DLQ. On an existing topic, the topic's strategy wins; a reliable producer attached to a `Non-Reliable` (`realtime`) topic is rejected.
3. **Partitioned topics:** omit `with_partitions` if the topic already exists; `create()` and `subscribe()` discover and attach to all partitions automatically using the base topic name.
4. **Always `ack()` or `nack()` on reliable topics:** unacked messages redeliver after `ack_timeout_ms`.
5. **Never hardcode tokens:** read JWTs from env vars (`DANUBE_TOKEN`) or files (`bootstrap_admin.token`), or pass a token supplier.

## Pick the reference for your target language

Read ONLY the reference file for the language you are writing:

- **Rust (`danube-client`):** [references/rust.md](references/rust.md)
- **Go (`github.com/danube-messaging/danube-go`):** [references/go.md](references/go.md)
- **Java (`com.danube-messaging:danube-client`):** [references/java.md](references/java.md)
- **Python (`danube-client` on PyPI):** [references/python.md](references/python.md)
