# Configuration & footprint

Every capacity in minimosq is a compile-time constant supplied by a
traits type. All broker state is sized from these, so a configuration's
cost is exactly `sizeof(minimosq::Broker<Traits, Transport>)` — a
constant you can `static_assert` against your RAM budget.

```cpp
struct MyTraits {
    static constexpr size_t max_connections = 8;
    static constexpr size_t max_sessions = 8;
    static constexpr size_t max_subscriptions_per_session = 8;
    static constexpr size_t max_topic_len = 128;
    static constexpr size_t max_client_id_len = 64;
    static constexpr size_t max_packet_size = 1024;
    static constexpr size_t max_payload_len = 512;
    static constexpr size_t max_retained = 16;
    static constexpr size_t max_pending_per_session = 8;
    static constexpr size_t max_inbound_qos2 = 8;
    static constexpr uint32_t connect_timeout_ms = 10000;
    static constexpr uint32_t max_idle_ms = 0;
};

minimosq::Broker<MyTraits, MyTransport> broker{transport};
```

## Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `max_connections` | `8` | Simultaneous transport connections (sockets). Connection indices handed to the broker must be < max_connections. |
| `max_sessions` | `8` | MQTT sessions, including disconnected persistent (clean-session=0) sessions. Must be >= max_connections to accept every connection. |
| `max_subscriptions_per_session` | `8` | Topic filters one session may hold. A SUBSCRIBE beyond this answers 0x80 for the excess entries. |
| `max_topic_len` | `128` | Longest accepted topic name / topic filter, in bytes. |
| `max_client_id_len` | `64` | Longest accepted client identifier, in bytes. Longer ids are refused with CONNACK 0x02. The spec only requires 23. |
| `max_packet_size` | `1024` | Largest accepted inbound packet body (variable header + payload). Bigger packets close the connection with Err::oversize. |
| `max_payload_len` | `512` | Largest payload the broker will *store* (retained messages, wills, and queued/in-flight QoS>0 deliveries). Pass-through QoS 0 delivery is bounded by max_packet_size instead. |
| `max_retained` | `16` | Retained messages held, one per topic. A full store is a best-effort miss: the message is still delivered live. |
| `max_pending_per_session` | `8` | Per-session outbound queue: in-flight QoS 1/2 messages plus messages queued for a disconnected persistent session. |
| `max_inbound_qos2` | `8` | Inbound QoS 2 PUBLISH ids being tracked for exactly-once delivery (between PUBLISH and PUBREL). Size to the peak number of unacknowledged QoS 2 publishes a client may have in flight. |
| `connect_timeout_ms` | `10000` | A connection must complete its CONNECT handshake within this time. |
| `max_idle_ms` | `0` | Reclaim connections from clients that connected with keep-alive 0 (which MQTT defines as "never time out") after this long without traffic. 0 disables it, matching the letter of the spec.  Without this, a client that connects with keep-alive 0 and then goes silent holds its connection and session slot forever. That is conformant, but on a broker with a handful of slots it is also all an attacker needs. The member is optional: traits that omit it behave as if it were 0. |

## Measured footprint

Produced by [`tools/footprint.cpp`](https://github.com/subtilitas/minimosq-mqtt/blob/main/tools/footprint.cpp) during the
documentation build, so these are real `sizeof` values, not estimates.

| Configuration | Connections | Sessions | Max packet | Max payload | `sizeof(Broker)` |
| --- | ---: | ---: | ---: | ---: | ---: |
| Minimal | 2 | 2 | 256 B | 128 B | **2,704 B** |
| Small | 4 | 4 | 512 B | 256 B | **12,608 B** |
| DefaultTraits | 8 | 8 | 1024 B | 512 B | **78,152 B** |
| Gateway | 16 | 24 | 2048 B | 1024 B | **611,432 B** |

Where the bytes go in the default configuration:

| Component | Bytes |
| --- | ---: |
| Per connection (frame parser + state) | 1,040 |
| Per session (subs, queues, will) | 7,248 |
| Per retained message | 664 |
| With TableAcl<8,16> instead of AllowAllSecurity | 80,152 |

There is no heap use and no hidden growth: the broker never allocates
after construction, so these numbers are also the peak.
