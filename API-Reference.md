# API reference

Extracted from the public declarations of the headers. minimosq is
header-only: add `include/` to your include path and include what you
use, or `<minimosq/minimosq.hpp>` for the portable core.

## Core

### `minimosq/core/error.hpp`

**Error codes.**

The library never throws. Every operation that can fail reports one of
these codes (or returns a bool/nullptr where the failure mode is obvious).

<details><summary>Public declarations</summary>

```cpp
enum class Err : unsigned char {
    ok = 0,
    truncated,
    malformed,
    oversize,
    capacity,
    state,
};
constexpr bool is_ok(Err e) noexcept;

// Human-readable name, intended for examples, tests and diagnostics.
inline const char* err_name(Err e) noexcept;
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/core/error.hpp)

### `minimosq/core/fixed_buffer.hpp`

**Fixed-capacity owned byte buffer.**

Owned storage for message payloads (retained messages, wills, queued
deliveries). Like FixedString, assignment fails instead of truncating.

<details><summary>Public declarations</summary>

```cpp
template <size_t Capacity> class FixedBuffer {
    static constexpr size_t capacity() noexcept;
    size_t size() const noexcept;
    bool empty() const noexcept;

    // Copy b into owned storage. Fails (unchanged) if b does not fit.
    bool assign(ByteSpan b) noexcept;
    void clear() noexcept;
    ByteSpan view() const noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/core/fixed_buffer.hpp)

### `minimosq/core/fixed_string.hpp`

**Fixed-capacity owned string.**

Owned storage for topic filters, client identifiers and similar short
UTF-8 text. Assignment fails (returning false) instead of truncating,
so capacity violations are always explicit.

<details><summary>Public declarations</summary>

```cpp
template <size_t Capacity> class FixedString {
    static constexpr size_t capacity() noexcept;
    size_t size() const noexcept;
    bool empty() const noexcept;

    // Copy s into owned storage. Fails (unchanged) if s does not fit.
    bool assign(StrView s) noexcept;
    void clear() noexcept;
    StrView view() const noexcept;
    bool equals(StrView s) const noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/core/fixed_string.hpp)

### `minimosq/core/pool.hpp`

**Fixed-capacity object pool.**

Slot-stable storage for objects with independent lifetimes (sessions,
retained messages). Objects keep their address from alloc() to
release(), so raw pointers/indices into the pool stay valid.

alloc() value-initialises: new (slot) T(). For a T with no
user-provided default constructor, value-initialisation itself
zero-initialises the object before any constructor or default member
initialiser runs. The zeroing is that rule, not a constructor doing
the work. It is what the broker relies on: slots are reused, and a
session must not start life holding the topic and payload bytes of
the client that had the slot before it. The guarantee covers members,
not the padding between them, which may still hold what the previous
occupant left; nothing here reads padding. A T with a user-provided
default constructor gets no zero-initialisation at all — that
constructor runs on its own — so a reuser relying on this must check
which case its type is in. Note that T() = default; declared in the
class is not user-provided and stays in the first case.

It costs one zeroing of sizeof(T) per alloc(). Measured with GCC 13 on
x86-64, a session at DefaultTraits is a little over 7 KB, so that is
roughly 7 KB per CONNECT; the figure moves with the traits, the
compiler and the ABI.

T must not throw on construction or destruction, and neither must a
callable passed to for_each(): both run inside noexcept members, so a
throwing one terminates. Within the library the only user-supplied
code reaching for_each() is the Observer, whose own contract carries
the same requirement.

<details><summary>Public declarations</summary>

```cpp
template <typename T, size_t Capacity> class Pool {
    Pool() = default;
    ~Pool();
    Pool(const Pool&) = delete;
    Pool& operator=(const Pool&) = delete;
    size_t size() const noexcept;
    bool empty() const noexcept;
    bool full() const noexcept;
    static constexpr size_t capacity() noexcept;

    // Default-construct an object in the first free slot; nullptr when full.
    T* alloc() noexcept;

    // Destroy an object previously returned by alloc(). A null pointer,
    // a pointer outside this pool, an interior pointer, or a slot that
    // is already free is ignored: without the check a double release
    // destroys the object twice and underflows count_ to SIZE_MAX.
    void release(T* p) noexcept;
    void clear() noexcept;

    // Slot index of an object owned by this pool.
    size_t index_of(const T* p) const noexcept;

    // Object in slot i, or nullptr if the slot is free.
    T* at(size_t i) noexcept;

    // Visit every live object. Iteration is by slot, so releasing the
    // current element (or any other) from inside f is safe; objects
    // allocated during iteration into earlier slots are not visited.
    template <typename F> void for_each(F&& f) noexcept;

    // First live object satisfying pred, or nullptr.
    template <typename Pred> T* find(Pred&& pred) noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/core/pool.hpp)

### `minimosq/core/span.hpp`

**Non-owning views over bytes and characters.**

ByteSpan and StrView are the two currencies the library trades in: raw
protocol bytes and UTF-8 topic/identifier text. Both are trivially
copyable, never own memory, and never allocate.

<details><summary>Public declarations</summary>

```cpp
constexpr size_t cstr_len(const char* s) noexcept;

// Read-only view of a byte range.
struct ByteSpan {
    const uint8_t* data = nullptr;
    size_t len = 0;
    constexpr ByteSpan() noexcept = default;
    constexpr ByteSpan(const uint8_t* d, size_t n) noexcept;
    constexpr bool empty() const noexcept;
    constexpr uint8_t operator[](size_t i) const noexcept;

    // Subview [offset, offset + count); out-of-range requests are clamped.
    constexpr ByteSpan slice(size_t offset, size_t count) const noexcept;
};
inline bool operator==(ByteSpan a, ByteSpan b) noexcept;
inline bool operator!=(ByteSpan a, ByteSpan b) noexcept;

// Read-only view of UTF-8 text. Not NUL-terminated.
struct StrView {
    const char* data = nullptr;
    size_t len = 0;
    constexpr StrView() noexcept = default;
    constexpr StrView(const char* d, size_t n) noexcept;

    // Implicit construction from a string literal / C string, for ergonomics
    // in application code and tests.
    constexpr StrView(const char* zstr) noexcept;

    // `StrView s = nullptr;` would otherwise walk off a null pointer in
    // cstr_len. Use StrView{} for the empty view.
    StrView(decltype(nullptr)) = delete;
    constexpr bool empty() const noexcept;
    constexpr char operator[](size_t i) const noexcept;
    ByteSpan bytes() const noexcept;
};
constexpr bool operator==(StrView a, StrView b) noexcept;
constexpr bool operator!=(StrView a, StrView b) noexcept;

// Reinterpret protocol bytes as text (MQTT strings are UTF-8 on the wire).
inline StrView as_str(ByteSpan b) noexcept;
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/core/span.hpp)

### `minimosq/core/static_vector.hpp`

**Fixed-capacity vector.**

A drop-in replacement for the small subset of std::vector the broker
needs, backed entirely by in-object storage. Never allocates, never
throws: push_back/emplace_back report failure instead.

T must not throw on value-initialisation, copy construction,
assignment or destruction. The mutators are noexcept and do all four
inside themselves — emplace_back() value-initialises with T(), which
zeroes a scalar rather than leaving it indeterminate, push_back()
copy-constructs, remove_ordered() and remove_unordered() assign from
an rvalue to close the gap, and clear() destroys — so a throwing
element type terminates rather than propagating. Assignment covers
both operators: an rvalue binds to a copy-assignment operator when
the type has no move assignment, so a throwing copy assignment is
just as fatal. The library stores scalars and aggregates of
fixed-size arrays here, none of which can throw; the requirement is
stated for anyone reusing the container.

Known deviation: ptr() launders the address of a slot whether or not
an object is live in it, and begin()/end() form that address on an
empty vector. [ptr.launder] requires a live object, so those two cases
are undefined by the letter of the standard. They are on the hottest
path in the library and no misbehaviour has been observed — the suite
runs clean under AddressSanitizer and UndefinedBehaviorSanitizer with
-fno-sanitize-recover=all. Recorded rather than papered over.

<details><summary>Public declarations</summary>

```cpp
template <typename T, size_t Capacity> class StaticVector {
    StaticVector() = default;
    ~StaticVector();

    // Element storage is in-object; copying could be added but the
    // library never needs it, so it is disabled to prevent accidents.
    StaticVector(const StaticVector&) = delete;
    StaticVector& operator=(const StaticVector&) = delete;
    size_t size() const noexcept;
    bool empty() const noexcept;
    bool full() const noexcept;
    static constexpr size_t capacity() noexcept;
    T& operator[](size_t i) noexcept;
    const T& operator[](size_t i) const noexcept;
    T* begin() noexcept;
    T* end() noexcept;
    const T* begin() const noexcept;
    const T* end() const noexcept;

    // Copy v into the next free slot. Returns false when full.
    bool push_back(const T& v) noexcept;

    // Default-construct in the next free slot and return it; nullptr when full.
    T* emplace_back() noexcept;

    // Remove element i, shifting the tail left. Preserves relative order —
    // the broker relies on this for in-order message delivery.
    // Out-of-range indices are ignored.
    void remove_ordered(size_t i) noexcept;

    // Remove element i by moving the last element into its place. O(1),
    // does not preserve order. Out-of-range indices are ignored.
    void remove_unordered(size_t i) noexcept;

    // No-op on an empty vector. The guard matters: without it size_
    // underflows to SIZE_MAX and every later iteration walks off the end,
    // which is a far worse failure than doing nothing.
    void pop_back() noexcept;
    void clear() noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/core/static_vector.hpp)

## Protocol

### `minimosq/protocol/constants.hpp`

**MQTT 3.1.1 wire-protocol constants.**

Reference: MQTT Version 3.1.1, OASIS Standard, 29 October 2014.
Section references in comments (e.g. [MQTT-2.2]) point into that text.

<details><summary>Public declarations</summary>

```cpp

// Control packet types, [MQTT-2.2.1].
enum class PacketType : uint8_t {
    connect = 1,
    connack = 2,
    publish = 3,
    puback = 4,
    pubrec = 5,
    pubrel = 6,
    pubcomp = 7,
    subscribe = 8,
    suback = 9,
    unsubscribe = 10,
    unsuback = 11,
    pingreq = 12,
    pingresp = 13,
    disconnect = 14,
};
enum class QoS : uint8_t {
    at_most_once = 0,
    at_least_once = 1,
    exactly_once = 2,
};

// CONNACK return codes, [MQTT-3.2.2.3].
enum class ConnackCode : uint8_t {
    accepted = 0,
    unacceptable_protocol = 1,
    identifier_rejected = 2,
    server_unavailable = 3,
    bad_credentials = 4,
    not_authorized = 5,
};
constexpr uint8_t protocol_level_311 = 4;
constexpr uint8_t suback_failure = 0x80;
constexpr uint32_t max_remaining_length = 268435455;
constexpr uint16_t max_utf8_len = 0xFFFF;
constexpr uint8_t make_first_byte(PacketType t, uint8_t flags) noexcept;
constexpr PacketType packet_type(uint8_t first_byte) noexcept;
constexpr uint8_t packet_flags(uint8_t first_byte) noexcept;

// PUBLISH fixed-header flag bits, [MQTT-3.3.1].
constexpr uint8_t publish_retain_bit = 0x01;
constexpr uint8_t publish_qos_shift = 1;
constexpr uint8_t publish_qos_mask = 0x06;
constexpr uint8_t publish_dup_bit = 0x08;
constexpr uint8_t reserved = 0x01;
constexpr uint8_t clean_session = 0x02;
constexpr uint8_t will = 0x04;
constexpr uint8_t will_qos_shift = 3;
constexpr uint8_t will_qos_mask = 0x18;
constexpr uint8_t will_retain = 0x20;
constexpr uint8_t password = 0x40;
constexpr uint8_t username = 0x80;

// Number of bytes the Remaining Length varint needs for value v.
constexpr size_t varint_size(uint32_t v) noexcept;

// Non-PUBLISH packets have fixed, mandated flag nibbles, [MQTT-2.2.2].
constexpr bool fixed_flags_valid(PacketType t, uint8_t flags) noexcept;
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/protocol/constants.hpp)

### `minimosq/protocol/frame.hpp`

**Incremental MQTT frame parser.**

A transport hands the broker whatever bytes arrived — half a packet,
three packets, one byte. FrameParser reassembles the stream into
complete control packets without ever allocating: the body buffer is
a template-sized array inside the parser (one parser per connection).

<details><summary>Public declarations</summary>

```cpp

// MaxBodySize bounds the Remaining Length (variable header + payload) of
// an accepted inbound packet; larger packets yield Err::oversize.
template <size_t MaxBodySize> class FrameParser {
    // Consume data, invoking on_packet(first_byte, body) for every
    // complete packet. body points into the parser's buffer and is only
    // valid during the call. on_packet returns false to stop consuming
    // (the caller is tearing the connection down); remaining input is
    // discarded and feed() returns Err::ok. The packet just delivered is
    // consumed, so the parser is left on a packet boundary: a later
    // feed() reads the next packet rather than this one again.
    //
    // On any non-ok result the parser is left in an undefined state and
    // the connection must be closed (or reset() called).
    template <typename F> Err feed(ByteSpan data, F&& on_packet);
    void reset() noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/protocol/frame.hpp)

### `minimosq/protocol/packets.hpp`

**MQTT 3.1.1 packet parsing and serialization.**

Parsers work on the body span produced by FrameParser and enforce the
*syntactic* rules of the spec (structure, flag consistency, trailing
bytes). Semantic rules that need broker state — client-id policy,
session handling, topic validity against capacities — live in the
broker.

Builders write complete packets (fixed header included) into a
caller-provided buffer and return the packet span, or an empty span
when it does not fit.

<details><summary>Public declarations</summary>

```cpp
struct ConnectPacket {
    StrView client_id;
    StrView will_topic;
    ByteSpan will_payload;
    StrView username;
    ByteSpan password;
    uint16_t keepalive_s = 0;
    uint8_t protocol_level = 0;
    QoS will_qos = QoS::at_most_once;
    bool protocol_name_ok = false;
    bool clean_session = false;
    bool has_will = false;
    bool will_retain = false;
    bool has_username = false;
    bool has_password = false;
};

// Parse a CONNECT body, [MQTT-3.1]. protocol_name_ok / protocol_level are
// reported rather than enforced so the broker can answer with the proper
// CONNACK code.
inline Err parse_connect(ByteSpan body, ConnectPacket& out);
struct PublishPacket {
    StrView topic;
    ByteSpan payload;
    uint16_t packet_id = 0;
    QoS qos = QoS::at_most_once;
    bool retain = false;
    bool dup = false;
};

// Parse a PUBLISH fixed-header flags + body, [MQTT-3.3].
inline Err parse_publish(uint8_t first_byte, ByteSpan body, PublishPacket& out);

// Parse the 2-byte packet-identifier body shared by PUBACK, PUBREC,
// PUBREL, PUBCOMP and UNSUBACK.
inline Err parse_packet_id_only(ByteSpan body, uint16_t& id);

// Streaming parser for the SUBSCRIBE/UNSUBSCRIBE payload: a packet id
// followed by one or more topic filters (each with a requested-QoS byte
// for SUBSCRIBE). Usage:
//
//   TopicListParser p{body, /*with_qos=*/true};
//   StrView filter; QoS qos;
//   while (p.next(filter, qos)) { ...handle entry... }
//   if (p.status() != Err::ok) { ...protocol error, close... }
class TopicListParser {
    TopicListParser(ByteSpan body, bool with_qos) noexcept;
    uint16_t packet_id() const noexcept;

    // Sticky result; Err::malformed also covers an empty filter list
    // ([MQTT-3.8.3-3] / [MQTT-3.10.3-2]).
    Err status() const noexcept;
    bool next(StrView& filter, QoS& qos) noexcept;
};

// Every builder needs at most this much room in front of the body for
// the fixed header (1 first byte + up to 4 Remaining Length bytes).
constexpr size_t packet_overhead = 5;

// Frame a body that was written at buf + packet_overhead: places the
// fixed header directly before the body so the packet is contiguous.
// Returns the full packet span, or an empty span when body_len exceeds
// what a Remaining Length varint can express — returning the span
// regardless would describe bytes that were never written.
inline ByteSpan frame_packet(uint8_t* buf, uint8_t first_byte, size_t body_len);
inline ByteSpan build_connack(uint8_t* buf, size_t cap, bool session_present, ConnackCode code);
inline ByteSpan build_publish(uint8_t* buf, size_t cap, StrView topic, ByteSpan payload, QoS qos, bool retain, bool dup, uint16_t packet_id);

// PUBACK / PUBREC / PUBREL / PUBCOMP / UNSUBACK all carry only a packet
// id; PUBREL gets its mandated flag nibble 0x02 [MQTT-3.6.1-1].
inline ByteSpan build_packet_id_only(uint8_t* buf, size_t cap, PacketType type, uint16_t packet_id);
inline ByteSpan build_pingresp(uint8_t* buf, size_t cap);
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/protocol/packets.hpp)

### `minimosq/protocol/reader.hpp`

**Bounds-checked big-endian byte reader.**

Reader consumes a ByteSpan front to back. Failure is sticky: once any
read runs past the end, ok() turns false, every later read yields a
zero/empty value, and the caller checks ok() once at the end. This
keeps parsing code linear and free of per-field error handling.

<details><summary>Public declarations</summary>

```cpp
class Reader {
    explicit Reader(ByteSpan s) noexcept;
    bool ok() const noexcept;
    size_t remaining() const noexcept;
    bool at_end() const noexcept;
    uint8_t u8() noexcept;
    uint16_t u16() noexcept;
    ByteSpan bytes(size_t n) noexcept;

    // 16-bit length-prefixed binary data, [MQTT-1.5.3].
    ByteSpan len_prefixed_bytes() noexcept;

    // 16-bit length-prefixed UTF-8 string.
    StrView utf8() noexcept;

    // Everything not yet consumed.
    ByteSpan rest() noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/protocol/reader.hpp)

### `minimosq/protocol/utf8.hpp`

**UTF-8 well-formedness validation for MQTT strings.**

[MQTT-1.5.3] requires that UTF-8 encoded strings are well-formed;
ill-formed sequences, U+0000, and UTF-16 surrogate code points must
cause the connection to be closed. This validator enforces exactly
that: encoding structure, no overlong forms, no surrogates, no NUL,
nothing above U+10FFFF.

<details><summary>Public declarations</summary>

```cpp
inline bool utf8_valid(StrView s) noexcept;
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/protocol/utf8.hpp)

### `minimosq/protocol/writer.hpp`

**Bounds-checked big-endian byte writer.**

Writer fills a caller-provided buffer front to back. Like Reader,
failure is sticky: an overflowing write flips ok() to false and the
buffer contents are considered garbage from then on. Callers check
ok() once when done.

<details><summary>Public declarations</summary>

```cpp
class Writer {
    Writer(uint8_t* buf, size_t cap) noexcept;
    bool ok() const noexcept;
    size_t size() const noexcept;
    ByteSpan span() const noexcept;
    void u8(uint8_t v) noexcept;
    void u16(uint16_t v) noexcept;
    void bytes(ByteSpan b) noexcept;

    // 16-bit length-prefixed UTF-8 string, [MQTT-1.5.3].
    void utf8(StrView s) noexcept;

    // MQTT Remaining Length varint, [MQTT-2.2.3].
    void varint(uint32_t v) noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/protocol/writer.hpp)

## Topics

### `minimosq/topic.hpp`

**MQTT topic names, topic filters, and wildcard matching.**

Implements the rules of [MQTT-4.7]:
- topic names carry no wildcards
- '+' matches exactly one level, '#' matches the remaining levels
  (including the parent level: "sport/#" matches "sport")
- filters starting with a wildcard do not match topics starting
  with '$' ($SYS-style topics)

Matching is byte-wise, which is correct for UTF-8 because '/' and the
wildcards are ASCII and UTF-8 never embeds ASCII bytes inside
multi-byte sequences.

<details><summary>Public declarations</summary>

```cpp

// Valid topic name for a PUBLISH: non-empty, well-formed UTF-8, no
// wildcards.
inline bool topic_name_valid(StrView name);

// Valid topic filter for a SUBSCRIBE/UNSUBSCRIBE: well-formed UTF-8,
// wildcards only in whole-level positions, '#' only at the end.
inline bool topic_filter_valid(StrView f);

// Does a (valid) filter match a (valid) topic name?
inline bool topic_matches(StrView filter, StrView name);

// Filter subsumption: does `cover` (a topic filter used as an ACL
// pattern) match every topic name that `filter` matches? Used to
// decide whether a subscription request stays inside a permitted
// subtree, e.g. cover "home/#" covers filter "home/+/temp" but
// "home/+" does not cover "home/#".
inline bool topic_filter_covers(StrView cover, StrView filter);
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/topic.hpp)

## Broker

### `minimosq/broker/broker.hpp`

**The broker core.**

Broker<Traits, Transport, Security, Observer> is a single-threaded
MQTT 3.1.1 broker. All state lives inside the object (sized by Traits
at compile time); after construction it never allocates and never
throws.

The transport drives the broker through four entry points:

```cpp
conn_open(ci, now_ms)        a new connection was accepted
conn_data(ci, bytes, now_ms) bytes arrived on a connection
conn_closed(ci)              the peer/transport closed a connection
tick(now_ms)                 called periodically for timeouts
```

and the broker talks back through the Transport policy:

```cpp
bool send(size_t ci, ByteSpan bytes)  queue bytes; false = fatal
void close(size_t ci)                 tear a connection down
```

Contract details:
- Connection indices are dense in [0, Traits::max_connections).
- When the broker calls close(ci), the transport must free the
  connection WITHOUT calling conn_closed(ci) back; conn_closed is
  only for closes the broker did not initiate.
- send() must queue the whole span (transports buffer internally);
  returning false means the span could not be taken. For traffic the
  broker did not generate that is a slow consumer and the connection
  is dropped; for a self-generated burst (retained replay, the queue
  flush on reconnect) it paces instead. See transport.hpp.
- now_ms is any monotonic millisecond clock; wrap-around is fine.

Reentrancy: teardown work (will publishing, transport close) is
deferred to flush_dead() at the tail of each entry point, so nothing
reenters the packet-build buffer while a message is being routed.

Observability: every decision worth recording is reported through the
Observer policy (see observer.hpp). The default records nothing and
costs nothing.

<details><summary>Public declarations</summary>

```cpp

// The security policy: authentication plus authorization. The broker
// authenticates once per CONNECT; the policy fills in a Context (any
// trivially copyable type — a role id, a permission bitmask) that is
// stored in the session and handed to every authorization check, so
// per-message checks never re-derive identity.
//
// Deny semantics (MQTT 3.1.1-conformant):
//   - authorize_publish == false  → the message is silently discarded
//     but still acknowledged (PUBACK/PUBREC); 3.1.1 has no error ack,
//     and silent drop avoids leaking topic existence [MQTT-3.3.5-2].
//     Wills pass through the same check when they fire.
//   - authorize_subscribe == false → SUBACK 0x80 for that entry.
//   - authorize_receive is checked per delivery (including retained
//     and queued messages), so a broadly-subscribed client still only
//     receives what it is cleared for.
//
// AllowAllSecurity is the default: every check passes.
struct AllowAllSecurity {
    struct Context {
    };
    ConnackCode authenticate(StrView client_id, const StrView* username, const ByteSpan* password, Context& ctx);
    bool authorize_publish(const Context&, StrView topic);
    bool authorize_subscribe(const Context&, StrView filter);
    bool authorize_receive(const Context&, StrView topic);
};
template <typename T, typename = void> struct traits_max_idle_ms {
    static constexpr uint32_t value = 0;
};
template <typename T> struct traits_max_idle_ms<T, decltype((void)T::max_idle_ms)> {
    static constexpr uint32_t value = T::max_idle_ms;
};
template <typename T, typename = void> struct traits_session_expiry_ms {
    static constexpr uint32_t value = 0;
};
template <typename T> struct traits_session_expiry_ms<T, decltype((void)T::session_expiry_ms)> {
    static constexpr uint32_t value = T::session_expiry_ms;
};
template <typename Traits, typename Transport, typename Security = AllowAllSecurity, typename Observer = NullObserver> class Broker {
    // The framed size of the widest packet the broker builds: either a
    // forwarded inbound packet, bounded by max_packet_size, or one built
    // from stored parts. A transport's outbound buffer must hold this.
    static constexpr size_t out_size = packet_overhead + (Traits::max_packet_size > stored_body_max ? Traits::max_packet_size;
    static constexpr size_t max_connections = Traits::max_connections;
    explicit Broker(Transport& transport) noexcept;
    Broker(const Broker&) = delete;
    Broker& operator=(const Broker&) = delete;
    Security& security() noexcept;
    Observer& observer() noexcept;

    // A new connection was accepted by the transport.
    Err conn_open(size_t ci, uint32_t now_ms);

    // The peer (or the transport on its own) closed the connection.
    // Counts as an abnormal disconnect: the will, if armed, is published.
    void conn_closed(size_t ci);

    // Bytes arrived. May contain partial or multiple packets.
    Err conn_data(size_t ci, ByteSpan data, uint32_t now_ms);

    // Drive timeouts: keep-alive expiry and CONNECT-handshake timeouts.
    void tick(uint32_t now_ms);

    // Publish a message that originates in the embedding application
    // (not from any client).
    Err publish(StrView topic, ByteSpan payload, QoS qos, bool retain);
    size_t retained_count() const noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/broker/broker.hpp)

### `minimosq/broker/config.hpp`

**Compile-time broker configuration.**

The broker is parameterized on a Traits type providing the constants
below. All storage is sized from these at compile time; the broker
performs no allocation, so the memory cost of a configuration is
sizeof(Broker<Traits, ...>), which can be inspected at build time
(e.g. with static_assert).

Define your own traits struct with the same members to tune capacity;
DefaultTraits documents each knob.

<details><summary>Public declarations</summary>

```cpp
struct DefaultTraits {
    // Simultaneous transport connections (sockets). Connection indices
    // handed to the broker must be < max_connections.
    static constexpr size_t max_connections = 8;

    // MQTT sessions, including disconnected persistent (clean-session=0)
    // sessions. At least max_connections to give every connection a
    // session of its own. A smaller value is supported: a CONNECT that
    // finds the pool full evicts the session disconnected longest, and
    // is refused with CONNACK 0x03 when every session is connected.
    static constexpr size_t max_sessions = 8;

    // Topic filters one session may hold. A SUBSCRIBE beyond this
    // answers 0x80 for the excess entries.
    static constexpr size_t max_subscriptions_per_session = 8;

    // Longest accepted topic name / topic filter, in bytes. The one
    // bound with four different consequences, because a filter can be
    // refused per entry and a topic cannot:
    //   - SUBSCRIBE filter too long: 0x80 for that entry, connection
    //     survives, the rest of the packet is granted normally.
    //   - PUBLISH topic too long: protocol_violation with Err::oversize
    //     and the connection closes. 3.1.1 has no per-message refusal,
    //     and a topic the broker cannot own could not be retained or
    //     queued, so half-delivering it is the worse answer.
    //   - Will topic too long: CONNACK 0x03, at CONNECT.
    //   - Broker::publish() with too long a topic: Err::oversize, no
    //     delivery.
    static constexpr size_t max_topic_len = 128;

    // Longest accepted client identifier, in bytes. Longer ids are
    // refused with CONNACK 0x02. The spec only requires 23.
    static constexpr size_t max_client_id_len = 64;

    // Largest accepted inbound packet body (variable header + payload).
    // Bigger packets close the connection with Err::oversize.
    static constexpr size_t max_packet_size = 1024;

    // Largest payload the broker will *store* (retained messages, wills,
    // and queued/in-flight QoS>0 deliveries). Pass-through QoS 0
    // delivery is bounded by max_packet_size instead.
    //
    // Exceeding it is invisible to a publishing *client*. A QoS>0
    // subscriber that would need an owned copy is skipped and
    // delivery_dropped is reported, but the PUBLISH is still
    // acknowledged, because 3.1.1 has no error acknowledgement and no
    // way for a server to advertise a limit. The Observer is the only
    // place a client publish shows it. Broker::publish() is not blind:
    // it returns Err::oversize for the same case.
    //
    // max_payload_len >= max_packet_size rules the case out for client
    // publishes, and == is the value to pick: an inbound payload travels
    // inside a body already bounded by max_packet_size, so headroom past
    // it is unreachable from the wire. That headroom is not wasted,
    // though — max_packet_size does not bound an application publish, so
    // it is what raises the ceiling for Broker::publish(). It costs
    // stored-message memory in every session queue and retained slot.
    //
    // Contrast max_topic_len, whose SUBSCRIBE half the client does see:
    // SUBACK carries a code per filter, so a refusal has somewhere to go.
    static constexpr size_t max_payload_len = 512;

    // Retained messages held, one per topic. A full store is a
    // best-effort miss: the message is still delivered live.
    static constexpr size_t max_retained = 16;

    // Per-session outbound queue: in-flight QoS 1/2 messages plus
    // messages queued for a disconnected persistent session.
    static constexpr size_t max_pending_per_session = 8;

    // Inbound QoS 2 PUBLISH ids being tracked for exactly-once
    // delivery (between PUBLISH and PUBREL). Size to the peak number of
    // unacknowledged QoS 2 publishes a client may have in flight.
    //
    // A client that exceeds it has the oldest tracked id forgotten,
    // reported as inbound_qos2_evicted. That id alone loses its
    // duplicate suppression: a redelivery of it is routed a second time.
    // The connection is kept, because the table outlives a disconnect —
    // dropping the client left a persistent session that no reconnect
    // could recover.
    static constexpr size_t max_inbound_qos2 = 8;

    // A connection must complete its CONNECT handshake within this
    // time. 0 disables it, as with the two windows below — a connection
    // that never sends CONNECT is then held until the peer drops it.
    static constexpr uint32_t connect_timeout_ms = 10000;

    // Reclaim connections from clients that connected with keep-alive 0
    // (which MQTT defines as "never time out") after this long without
    // traffic. 0 disables it, matching the letter of the spec.
    //
    // Without this, a client that connects with keep-alive 0 and then
    // goes silent holds its connection and session slot forever. That is
    // conformant, but on a broker with a handful of slots it is also all
    // an attacker needs. The member is optional: traits that omit it
    // behave as if it were 0.
    static constexpr uint32_t max_idle_ms = 0;

    // Discard a disconnected persistent (clean-session=0) session after
    // this long without a connection. 0 disables it, which is the letter
    // of MQTT 3.1.1 — the protocol has no session expiry, so a session
    // is meant to live until its client returns.
    //
    // That is fine for a closed system and untenable for an open one. A
    // client that connects with clean-session=0 and then disconnects
    // cleanly leaves its session behind forever; max_sessions of those
    // fill the pool with no connection left to reclaim, and every later
    // client gets CONNACK 0x03. Independently of this timer the broker
    // evicts the longest-disconnected session rather than refuse a new
    // client, so a full pool is never fatal — but the timer is what
    // stops dead sessions accumulating in the first place, and eviction
    // is the fallback, not the plan. The member is optional: traits that
    // omit it behave as if it were 0.
    static constexpr uint32_t session_expiry_ms = 0;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/broker/config.hpp)

### `minimosq/broker/observer.hpp`

**Broker observability seam.**

The broker already decides everything worth recording: why a
connection went away, which packet was a protocol violation, which
message could not be stored, which delivery was dropped. Without a
seam none of it is visible from outside, so an integrator can log
authentication and authorization decisions (through the Security
policy) and nothing else.

Observer is the fourth Broker template parameter. It follows the same
static-polymorphism pattern as Transport and Security: one method, no
virtuals, no allocation, and the default (NullObserver) has an empty
body that optimizes away entirely.

```cpp
struct MyObserver {
    void on_event(const minimosq::Event& e) noexcept {
        log(event_kind_name(e.kind), e.client_id, e.topic);
    }
};
minimosq::Broker<Traits, Transport, Security, MyObserver> broker{transport};
```

The contract:

* on_event() is called from inside a broker entry point, on the same
  thread, with the broker mid-operation. It must not call back into
  the broker (publish(), conn_data(), …). Copy what you need and
  return.

  The consequence is worse than a garbled packet. receive_denied and
  the delivery drops are raised from inside the loop over sessions
  that routes a publish, and that loop holds a reference to the
  session it is visiting. A nested publish() runs its own routing
  and then the deferred teardown, which can release that very
  session — leaving the outer loop reading an object that no longer
  exists. connection_closed is raised while its connection is being
  torn down, so re-entering with conn_data() for it feeds a parser
  mid-teardown.

  Republishing an event to an audit topic is the obvious way to hit
  this. Queue it and publish from your own loop instead. Nothing
  enforces the rule: it is a contract, not a guard.
* on_event() must not throw. The broker's own entry points are not
  noexcept, but some of the paths that reach on_event() run inside
  Pool::for_each(), which is noexcept — the loop over sessions that
  routes a publish is one — so an exception leaving on_event() on
  such a path terminates rather than propagating. The requirement
  covers every event: an observer cannot tell which path raised
  one.
* Every StrView in an Event borrows broker-owned storage and is
  valid only for the duration of the call.
* Events are notifications, not a control point. Nothing the
  observer does changes what the broker then does.

Adding a new EventKind is not a breaking change: an observer switching
on kind does not match the new value. That is why this is one
method with a tagged struct rather than a method per event.

<details><summary>Public declarations</summary>

```cpp
enum class EventKind : uint8_t {
    connection_opened,
    connection_closed,
    connect_refused,
    protocol_violation,
    transport_send_failed,
    connect_timeout,
    keepalive_timeout,
    idle_timeout,
    session_created,
    session_resumed,
    session_taken_over,
    session_expired,
    session_evicted,
    publish_denied,
    subscribe_denied,
    receive_denied,
    retained_store_failed,
    retained_stale_purged,
    delivery_dropped,
    inbound_qos2_evicted,
};
inline const char* event_kind_name(EventKind k) noexcept;

// A broker event. Every field beyond `kind` is optional context; which
// ones are set is listed against each EventKind above. Unset fields hold
// the defaults below, so an observer that reads one that does not apply
// gets an empty view rather than garbage.
struct Event {
    static constexpr size_t no_conn = static_cast<size_t>(-1);
    EventKind kind;
    size_t ci = no_conn;
    StrView client_id;
    StrView topic;
    Err err = Err::ok;
    ConnackCode connack = ConnackCode::accepted;
    QoS qos = QoS::at_most_once;
    explicit Event(EventKind k) noexcept;
};

// The default: records nothing, costs nothing.
struct NullObserver {
    void on_event(const Event&) noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/broker/observer.hpp)

### `minimosq/broker/retained.hpp`

**Retained message store.**

One entry per topic, in a fixed pool with linear lookup — retained
stores on embedded brokers are small, and simplicity wins over an
index structure.

<details><summary>Public declarations</summary>

```cpp

// Outcome of RetainedStore::set().
enum class RetainStatus : unsigned char {
    stored,
    dropped,
    stale_purged,
};
template <typename Traits> class RetainedStore {
    struct Entry {
        FixedString<Traits::max_topic_len> topic;
        FixedBuffer<Traits::max_payload_len> payload;
        QoS qos = QoS::at_most_once;
    };

    // Store or replace the retained message for a topic.
    //
    // A message too large to own, or a full store, cannot be kept: the
    // broker treats that as best-effort and still forwards the message
    // to live subscribers. What must not happen is the *previous* value
    // surviving — a retained topic is a last-known-value slot, and a
    // subscriber joining later would be handed a stale reading that
    // looks current, with nothing anywhere saying it is stale. So a
    // refused update evicts what was there and reports stale_purged.
    RetainStatus set(StrView topic, ByteSpan payload, QoS qos) noexcept;
    void remove(StrView topic) noexcept;

    // Visit every retained message, matched or not. Used by SUBSCRIBE,
    // which decides per message which of the session's freshly granted
    // filters cover it — so it must see each stored message once, not
    // once per filter.
    template <typename F> void for_each(F&& f) noexcept;

    // Visit every retained message matching a topic filter.
    template <typename F> void for_each_match(StrView filter, F&& f) noexcept;
    size_t size() const noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/broker/retained.hpp)

### `minimosq/broker/session.hpp`

**MQTT session state.**

A Session is the MQTT-level state of a client, identified by its
client id. It outlives the network connection when the client
connected with clean-session=0. Sessions live in a fixed Pool inside
the broker; all members are fixed-capacity.

<details><summary>Public declarations</summary>

```cpp

// Delivery state of an outbound (broker → client) message.
enum class OutState : unsigned char {
    queued,
    awaiting_puback,
    awaiting_pubrec,
    awaiting_pubcomp,
};

// AuthCtx is the security policy's per-session Context: the "principal"
// produced by authentication, consulted by every authorization check.
template <typename Traits, typename AuthCtx> struct Session {
    struct Subscription {
        FixedString<Traits::max_topic_len> filter;
        QoS granted = QoS::at_most_once;

        // Scratch flag owned by SUBSCRIBE handling: set when *this*
        // SUBSCRIBE granted the entry, cleared once its retained
        // messages have been replayed. Never read outside that handler.
        bool retain_pending = false;
    };

    // An owned copy of a QoS 1/2 message being delivered to this
    // session (in flight, or queued while the client is offline).
    struct OutMsg {
        FixedString<Traits::max_topic_len> topic;
        FixedBuffer<Traits::max_payload_len> payload;
        uint16_t packet_id = 0;
        QoS qos = QoS::at_least_once;
        OutState state = OutState::queued;
        bool retain = false;
        bool dup = false;

        // A PUBREL the transport refused. Nothing else retransmits one
        // between reconnects, so without this the session would sit in
        // awaiting_pubcomp and the QoS 2 flow would never complete.
        bool resend_pubrel = false;
    };
    static constexpr uint16_t no_conn = 0xFFFF;
    FixedString<Traits::max_client_id_len> client_id;
    StaticVector<Subscription, Traits::max_subscriptions_per_session> subs;

    // Outbound deliveries in order; in-order delivery relies on ordered
    // removal. Survives reconnects of a persistent session.
    StaticVector<OutMsg, Traits::max_pending_per_session> pending;
    uint16_t last_packet_id = 0;

    // Inbound QoS 2 PUBLISH packet ids between PUBLISH and PUBREL,
    // for exactly-once delivery. Survives reconnects of a persistent
    // session, as the spec requires.
    StaticVector<uint16_t, Traits::max_inbound_qos2> inbound_qos2;

    // Will message, armed while the client is connected and discarded
    // on a clean DISCONNECT.
    FixedString<Traits::max_topic_len> will_topic;
    FixedBuffer<Traits::max_payload_len> will_payload;
    QoS will_qos = QoS::at_most_once;
    bool will_retain = false;
    bool has_will = false;

    // How many retained entries the in-progress replay has already
    // visited. Non-zero only while a replay is paused because the
    // transport could not take the next packet; see replay_retained().
    uint16_t retain_cursor = 0;
    bool clean_session = true;
    uint16_t conn = no_conn;

    // Set when the connection goes away, read only while disconnected.
    // disconnect_ms drives Traits::session_expiry_ms; disconnect_order
    // is a monotonic ticket that answers "which of these has been gone
    // longest" without the wrap ambiguity a millisecond clock has once a
    // session has been idle for more than ~24 days.
    uint32_t disconnect_ms = 0;
    uint32_t disconnect_order = 0;

    // Refreshed by authenticate() on every (re)connect.
    AuthCtx auth_ctx;
    bool connected() const noexcept;
    Subscription* find_sub(StrView filter) noexcept;
    bool has_inbound_qos2(uint16_t id) const noexcept;
    void remove_inbound_qos2(uint16_t id) noexcept;

    // Next unused outbound packet id (non-zero, [MQTT-2.3.1]).
    uint16_t alloc_packet_id() noexcept;

    // First pending entry with a given id in one of the given states.
    OutMsg* find_pending(uint16_t id, OutState a, OutState b, size_t* index) noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/broker/session.hpp)

### `minimosq/broker/table_acl.hpp`

**TableAcl: a role-based, deny-by-default security policy.**

backed by fixed tables.

Users map credentials to a role; rules grant a role read and/or
write access to a topic pattern (normal filter syntax, so
"sensors/+/data" works). Everything a role is not explicitly
granted is denied. Populate the tables at startup; the policy is
fully static afterwards.

```cpp
minimosq::TableAcl<4, 8> acl_config;   // or via Broker::security()
acl_config.add_user("sensor-1", "s3cret", ROLE_SENSOR);
acl_config.add_rule(ROLE_SENSOR, "sensors/#", TableAcl<4,8>::write);
```

Semantics:
- authenticate: username/password looked up in the user table;
  unknown user and wrong password both answer bad_credentials (no
  username enumeration). Clients without a username are rejected
  unless allow_anonymous(role) was called.
- authorize_subscribe uses filter subsumption: the requested
  filter must lie entirely inside a granted read pattern, so a
  client cleared for "home/#" cannot subscribe to "#". The
  per-delivery receive check backs this up regardless.

Security notes:
- Usernames and passwords are both compared in constant time
  with respect to their contents, so neither the presence of a
  username nor how far a guess matches one is observable. The
  length of a stored secret is: the comparison runs over the
  shorter of the two. Both are stored and transmitted in plain
  text — that is MQTT 3.1.1. Run TLS underneath (see docs/tls.md)
  for anything real, and swap the comparison for a salted-hash
  check if plaintext storage does not fit your threat model (the
  policy interface doesn't care).
- An empty password is a legal credential. add_user(name, "", role)
  registers one, and a CONNECT carrying that username with no
  password field satisfies it: an absent password reaches
  authenticate() as an empty span, and the compare against an empty
  stored secret succeeds. Anyone who knows the username then holds
  the role. A configuration loader that leaves the password field
  empty produces this silently, so reject an empty password in the
  caller if it is not what the deployment means.
- Identity is username-based. For client-certificate or
  client-id-based identity, write your own policy; this file is
  also the worked example for that.

<details><summary>Public declarations</summary>

```cpp
template <size_t MaxUsers, size_t MaxRules, size_t MaxNameLen = 32, size_t MaxSecretLen = 32, size_t MaxPatternLen = 64> class TableAcl {
    struct Context {
        uint8_t role = 0;
    };
    enum Access : uint8_t {
        read = 1,
        write = 2,
        read_write = 3,
    };

    // False when the table is full, an argument exceeds a capacity, or
    // the username is already registered (a duplicate is almost always a
    // config typo, and silently keeping the first entry hides it). An
    // empty password is accepted and is a usable credential; see the
    // security notes at the top of this file for what it admits.
    bool add_user(StrView username, StrView password, uint8_t role);

    // Give clients that connect without a username this role. Without
    // this call, anonymous clients are refused (not_authorized).
    void allow_anonymous(uint8_t role);
    bool add_rule(uint8_t role, StrView pattern, Access access);
    ConnackCode authenticate(StrView client_id, const StrView* username, const ByteSpan* password, Context& ctx);
    bool authorize_publish(const Context& c, StrView topic);
    bool authorize_receive(const Context& c, StrView topic);
    bool authorize_subscribe(const Context& c, StrView filter);
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/broker/table_acl.hpp)

## Transports

### `minimosq/transport.hpp`

**The transport contract.**

The broker is transport-agnostic: it never touches sockets, only
abstract connection indices. A transport is any type that satisfies
the compile-time policy below (static polymorphism — no virtual
dispatch, the broker is templated on the transport type).

```cpp
struct MyTransport {
    // Queue bytes for transmission on a connection. The whole span
    // must be accepted (buffer internally). Return false when the
    // span cannot be taken — typically the output buffer is full
    // after the transport already tried to drain it.
    //
    // What the broker makes of a refusal depends on what it was
    // sending. For traffic driven by the peer or by another client
    // it is a slow consumer and the connection is dropped. For a
    // burst the broker generated itself — retained replay, the
    // queue flush on reconnect — a refusal only says the broker
    // outran the buffer, so it pauses and resumes on a later pass
    // rather than punishing the peer for it.
    //
    // Do NOT call back into the broker from here, conn_closed()
    // included. send() runs inside the loop over sessions that
    // routes a publish, and inside the queue flush, both of which
    // hold a reference to the session being served; conn_closed()
    // runs the deferred teardown, which can release that session
    // and leave the caller reading an object that no longer
    // exists.
    //
    // A peer found dead while sending is reported the same way as
    // any other refusal: return false. What follows depends on what
    // the broker was sending, per the paragraph above — ordinary
    // traffic drops the connection, a self-generated burst paces
    // and tries again. A transport that must not be asked again
    // closes the connection on its own next pass and reports it
    // through conn_closed() from there, not from inside send().
    bool send(size_t conn, minimosq::ByteSpan bytes);

    // Tear a connection down (broker-initiated). Free the slot and
    // do NOT call Broker::conn_closed() back — that entry point is
    // only for closes the broker did not initiate. Flushing
    // already-queued bytes first is best effort but expected, so
    // refusal packets (CONNACK with an error code) reach the peer.
    void close(size_t conn);
};
```

The transport drives the broker in return:

```cpp
broker.conn_open(ci, now_ms);        // after accepting a connection
broker.conn_data(ci, bytes, now_ms); // whenever bytes arrive
broker.conn_closed(ci);              // peer hung up / io error
                                     // (no timestamp: see below)
broker.tick(now_ms);                 // periodically (e.g. every 100 ms)
```

Rules:
- Connection indices are dense in [0, Traits::max_connections);
  the transport owns their allocation.
- Single-threaded: all calls into one broker must come from the
  same thread (or be externally serialized).
- now_ms is a monotonic millisecond clock; wrap-around is handled.

- conn_closed() takes no timestamp. The disconnect it records — the
  one Traits::session_expiry_ms measures from — is stamped with the
  most recent time the broker was given, so the error is bounded by
  the interval between the calls that record the clock, conn_data()
  and tick(). Which way it runs is the transport's ordering.
  Reporting the close before the next timestamped call — what both
  reference transports do, one poll pass — leaves the stamp at or
  before the real close, so the expiry deadline is early by up to
  that interval. Calling tick() first, after the peer has already
  gone, stamps the close late by the same bound. A
  session_expiry_ms comparable to the interval is the case to watch
  either way; it is in milliseconds and nothing constrains it to be
  larger. The ordering used to pick an eviction victim is a
  counter, not a clock, and is unaffected.

- A transport may publish `static constexpr size_t max_connections`.
  When it does, Broker static_asserts that it is at least
  Traits::max_connections, which catches a mis-sized transport at
  compile time instead of as an out-of-bounds write.

- A transport that buffers outbound bytes may publish
  `static constexpr size_t out_buf_size`. When it does, Broker
  static_asserts that it is at least Broker::out_size — the framed
  size of the widest packet the broker builds, which is more than
  Traits::max_packet_size, that being a bound on an inbound body.
  A buffer smaller than one packet can never send that packet, to
  any peer, at any speed, so send() would fail forever rather than
  transiently.

See transports/posix/ for reference implementations (TCP, unix
domain sockets, pipes) and transports/tls_adapter.hpp for how a TLS
engine slots in between.

<details><summary>Public declarations</summary>

```cpp

// A transport that swallows everything. Useful for tests and for
// exercising application-side publish logic without any I/O.
// A transport that publishes its connection capacity lets the broker
// check at compile time that the two agree; one that does not is
// assumed to be correctly sized (0 = "did not say").
template <typename T, typename = void> struct transport_max_connections {
    static constexpr size_t value = 0;
};
template <typename T> struct transport_max_connections<T, decltype((void)T::max_connections)> {
    static constexpr size_t value = T::max_connections;
};

// Likewise for the outbound buffer: a transport that publishes its
// capacity lets the broker check that a whole packet fits, and one that
// does not (or that does not buffer at all) is left alone.
template <typename T, typename = void> struct transport_out_buf_size {
    static constexpr size_t value = 0;
};
template <typename T> struct transport_out_buf_size<T, decltype((void)T::out_buf_size)> {
    static constexpr size_t value = T::out_buf_size;
};

// The tighter of a wrapper's own capacity and the one it wraps. A
// wrapped transport that publishes nothing (0) constrains nothing.
constexpr size_t narrower_capacity(size_t own, size_t wrapped) noexcept;
struct NullTransport {
    bool send(size_t conn, ByteSpan bytes) noexcept;
    void close(size_t conn) noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transport.hpp)

## Transport implementations

### `minimosq/transports/posix/common.hpp`

**Shared bits for the POSIX example transports.**

These transports are reference implementations for hosted POSIX
systems; the broker core itself never includes OS headers.

<details><summary>Public declarations</summary>

```cpp

// Monotonic milliseconds. Wraps every ~49 days, which the broker's
// deadline arithmetic is built to tolerate.
inline uint32_t posix_now_ms() noexcept;

// Disable Nagle's algorithm on a TCP socket. The transports coalesce
// their own writes (one per connection per poll pass), so Nagle would
// only add a round trip's wait to a write that is already complete.
// Compiles to nothing where the option is not defined; the return value
// is ignored because there is nothing useful to do with a refusal.
inline void set_nodelay(int fd) noexcept;
inline bool set_nonblocking(int fd) noexcept;

// Fixed-size output ring buffer: bytes the peer has not accepted yet.
template <size_t Capacity> class OutRing {
    size_t size() const noexcept;
    bool empty() const noexcept;

    // Append the whole span or nothing (false = overflow).
    bool append(ByteSpan b) noexcept;

    // Longest contiguous readable chunk (for a single write()).
    ByteSpan front_chunk() const noexcept;
    void consume(size_t n) noexcept;
    void clear() noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transports/posix/common.hpp)

### `minimosq/transports/posix/pipe.hpp`

**Pipe transport (POSIX example).**

Serves exactly one client over a pair of file descriptors: one to
read MQTT bytes from, one to write them to. The descriptors can be
anything stream-like — pipe(2) ends, FIFOs, a pty, a socketpair
half, stdin/stdout of a forked child. This is the smallest possible
demonstration of the transport contract, and the natural fit when
the "network" is another process on the same box.

The single connection uses index 0; the broker's Traits only needs
max_connections >= 1.

Write policy is the one StreamServerTransport uses: send() appends,
and the ring is written once at the end of each poll pass, after
broker.tick().

Usage:
```cpp
minimosq::PipeTransport<> transport;
transport.open(read_fd, write_fd);
minimosq::Broker<Traits, decltype(transport)> broker{transport};
transport.run(broker);   // returns when the connection ends
```

<details><summary>Public declarations</summary>

```cpp
template <size_t OutBufSize = 4096> class PipeTransport {
    // The pipe transport serves exactly one connection, index 0.
    static constexpr size_t max_connections = 1;

    // See StreamServerTransport: published so Broker can check that one
    // whole packet fits in the outbound ring.
    static constexpr size_t out_buf_size = OutBufSize;

    // See StreamServerTransport: bounded drain so a chatty peer cannot
    // starve broker.tick().
    static constexpr int max_reads_per_pass = 8;
    PipeTransport() = default;
    PipeTransport(const PipeTransport&) = delete;
    PipeTransport& operator=(const PipeTransport&) = delete;
    ~PipeTransport();

    // Takes ownership of both descriptors, on success and on failure
    // alike: when open() returns false it has closed whatever it was
    // given, and the transport is left closed. The caller never closes a
    // descriptor it has passed here — doing so after a failure would
    // close a number the kernel has since handed to something else.
    //
    // Calling open() again closes the pair it already holds first, and
    // a failed open() leaves the transport closed either way. A
    // descriptor this transport already holds cannot be handed back:
    // it is closed by that step, so open() refuses rather than take a
    // number that is no longer what the caller meant.
    bool open(int read_fd, int write_fd);
    bool closed() const noexcept;
    bool send(size_t ci, ByteSpan bytes);
    void close(size_t ci);
    template <typename B> int poll_once(B& broker, int timeout_ms);

    // Run until the connection ends (or stop() is called).
    template <typename B> void run(B& broker, int tick_ms = 100);
    void stop() noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transports/posix/pipe.hpp)

### `minimosq/transports/posix/stream_server.hpp`

**Poll()-based stream-socket server transport.**

The listening-socket setup is the only difference between a TCP and
a unix-domain-socket MQTT server, so both (tcp.hpp, unix_socket.hpp)
derive from this class and provide open(). Everything here is
nonblocking; each connection owns a fixed output ring for bytes the
peer has not accepted yet.

Write policy: send() only appends. Every ring that gained bytes during
a poll pass is written once at the end of that pass, after
broker.tick(), so a pass costs one send() per connection rather than
one per packet. A ring that fills mid-pass is written and the append
retried once; a span that still does not fit is refused (send()
returns false) and the broker drops the connection as a slow consumer.

<details><summary>Public declarations</summary>

```cpp
constexpr int stream_send_flags = MSG_NOSIGNAL;
constexpr int stream_send_flags = 0;
template <size_t MaxConns, size_t OutBufSize = 4096> class StreamServerTransport {
    // Published so Broker can static_assert that the transport has at
    // least Traits::max_connections slots.
    static constexpr size_t max_connections = MaxConns;

    // Published so Broker can static_assert that one whole packet fits.
    // OutBufSize is declared here and max_packet_size in Traits, with
    // nothing forcing them to agree.
    static constexpr size_t out_buf_size = OutBufSize;

    // Reads taken from one connection per poll pass. Without a cap, a
    // peer that keeps its socket full is drained until EAGAIN, which
    // starves every other connection and stops broker.tick() — and with
    // it the keep-alive and handshake timeouts — from running at all.
    static constexpr int max_reads_per_pass = 8;
    StreamServerTransport() = default;
    StreamServerTransport(const StreamServerTransport&) = delete;
    StreamServerTransport& operator=(const StreamServerTransport&) = delete;
    ~StreamServerTransport();

    // Queue bytes; they leave at the end of the current poll pass, or at
    // the end of the next one when called from outside poll_once().
    bool send(size_t ci, ByteSpan bytes);
    void close(size_t ci);

    // The descriptor behind a connection index, or -1 when the slot is
    // free. For peer-address lookups and socket options; the transport
    // keeps ownership.
    int native_handle(size_t ci) const noexcept;

    // One poll iteration. Returns the number of fds with events, 0 on
    // timeout/EINTR. Always calls broker.tick() once, then writes every
    // ring that gained bytes during the pass.
    template <typename B> int poll_once(B& broker, int timeout_ms);

    // Run until stop(). tick_ms bounds the poll timeout so timeouts and
    // keep-alives are checked regularly.
    template <typename B> void run(B& broker, int tick_ms = 100);

    // Callable from a signal handler.
    void stop() noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transports/posix/stream_server.hpp)

### `minimosq/transports/posix/tcp.hpp`

**TCP server transport (POSIX example).**

Usage:
```cpp
minimosq::TcpTransport<Traits::max_connections> transport;
if (!transport.open(1883)) { ...error... }
minimosq::Broker<Traits, decltype(transport)> broker{transport};
transport.run(broker);
```

<details><summary>Public declarations</summary>

```cpp
template <size_t MaxConns, size_t OutBufSize = 4096> class TcpTransport : public StreamServerTransport<MaxConns, OutBufSize> {
    // Listen on all interfaces. Pass port 0 to let the OS pick one
    // (see port() afterwards — handy for tests).
    //
    // bind_addr restricts the listening interface: "127.0.0.1" keeps a
    // plaintext broker off the network entirely, which is the right
    // default for anything not fronted by TLS. nullptr means all
    // interfaces.
    bool open(uint16_t port, const char* bind_addr = nullptr);

    // The actually bound port (differs from open()'s argument for port 0).
    uint16_t port() const;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transports/posix/tcp.hpp)

### `minimosq/transports/posix/unix_socket.hpp`

**Unix domain socket server transport (POSIX example).**

Identical to the TCP transport except for the listening socket:
everything else lives in StreamServerTransport. Handy for brokers
that only serve local processes (no network exposure, no ports).

Usage:
```cpp
minimosq::UnixSocketTransport<Traits::max_connections> transport;
if (!transport.open("/tmp/minimosq.sock")) { ...error... }
minimosq::Broker<Traits, decltype(transport)> broker{transport};
transport.run(broker);
```

<details><summary>Public declarations</summary>

```cpp
template <size_t MaxConns, size_t OutBufSize = 4096> class UnixSocketTransport : public StreamServerTransport<MaxConns, OutBufSize> {
    ~UnixSocketTransport();

    // The socket file is created with mode 0600 by default: this
    // transport's entire security story is filesystem permissions, and
    // inheriting the process umask usually means 0755 — connectable by
    // every local user. Pass a wider mode (e.g. 0660 with a shared
    // group) deliberately if clients run as other users.
    bool open(const char* path, mode_t mode = 0600);
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transports/posix/unix_socket.hpp)

### `minimosq/transports/tls_adapter.hpp`

**TLS integration seam (interface only, no TLS code).**

The broker core stays dependency-free, so minimosq does not ship a
TLS implementation. What it ships is the *seam*: TlsAdapter slots
between any raw transport and the broker, so that the wire carries
ciphertext while the broker sees plaintext:

```cpp
TcpTransport  ⟷  TlsAdapter<Engine>  ⟷  Broker
(ciphertext)      (your TLS library)     (plaintext)
```

Both interfaces the adapter implements already exist in this
library: towards the broker it is a Transport (send/close, see
transport.hpp), towards the raw transport it poses as the broker
(conn_open/conn_data/conn_closed/tick). No other component changes.

You provide the Engine, one instance per connection, backed by the
TLS library of your choice (mbedTLS and wolfSSL are the usual
embedded picks — see docs/tls.md for the mapping):

```cpp
struct MyTlsEngine {
    // Fresh connection; drop all handshake/session state.
    void reset();

    // Wire bytes arrived. Feed them to the TLS library. Any
    // decrypted application data goes into `plain` (up to cap,
    // set plain_len); any handshake/alert records the library
    // wants to transmit go into `cipher` (set cipher_len).
    // Return false on a fatal TLS error (connection is dropped).
    bool on_ciphertext(minimosq::ByteSpan in,
                       uint8_t* plain, size_t plain_cap, size_t& plain_len,
                       uint8_t* cipher, size_t cipher_cap, size_t& cipher_len);

    // Encrypt application data for transmission.
    // Return false on error (or if called before the handshake is
    // complete and the library cannot buffer).
    bool encrypt(minimosq::ByteSpan plain,
                 uint8_t* cipher, size_t cipher_cap, size_t& cipher_len);

    // OPTIONAL. An engine that buffers a record — accepting it from
    // encrypt() with nothing to write yet — must offer this, or the
    // record never leaves: encrypt() reporting success is the only
    // signal the broker gets, and it moves on. The adapter calls it
    // once per connection per pass and writes whatever comes back.
    // Return false on a fatal TLS error. Engines that never buffer
    // may omit it.
    bool drain(uint8_t* cipher, size_t cipher_cap, size_t& cipher_len);

    // OPTIONAL. Bytes a record adds to the plaintext it carries.
    // When given, the adapter subtracts it from the buffer size it
    // publishes, so Broker's outbound-size check accounts for the
    // growth instead of discovering it as a refusal at run time —
    // which is an abnormal disconnect, and publishes the will.
    static constexpr size_t record_overhead = 0;
};
```

NullTlsEngine below is a pass-through with exactly this shape — it
demonstrates and compile-checks the wiring but performs NO
encryption. It is not a security boundary of any kind.

<details><summary>Public declarations</summary>

```cpp

// Undefined: named only inside decltype, to form an lvalue of a type.
template <typename T> T& lvalue() noexcept;

// An engine that buffers records offers drain(); one that never does may
// omit it, and the adapter then has nothing to pump.
template <typename E, typename = void> struct engine_has_drain {
    static constexpr bool value = false;
};
template <typename E> struct engine_has_drain<E, decltype((void)static_cast<bool>(tls_detail::lvalue<E>().drain( tls_detail::lvalue<uint8_t*>(), tls_detail::lvalue<size_t>(), tls_detail::lvalue<size_t>())))> {
    // The cast is the point: a drain() returning void matches the shape
    // but not the contract, and would fail to compile where the adapter
    // tests the result. It is rejected here instead.
    static constexpr bool value = true;
};

// Bytes a record adds to its plaintext; 0 when the engine does not say.
template <typename E, typename = void> struct engine_record_overhead {
    static constexpr size_t value = 0;
};
template <typename E> struct engine_record_overhead<E, decltype((void)size_t{E::record_overhead})> {
    // Braced, so a member that is not a non-narrowing size_t constant —
    // signed, or too wide — is not detected rather than subtracted.
    static constexpr size_t value = size_t;
};

// Wiring demonstration only: copies bytes through unchanged.
struct NullTlsEngine {
    void reset() noexcept;

    // `cipher` is an out parameter of the Engine interface — a real TLS
    // engine writes its handshake and alert records there. This
    // pass-through engine has none to emit, but the signature has to
    // match the contract, so it cannot become a pointer to const.
    // NOLINTBEGIN(readability-non-const-parameter)
    bool on_ciphertext(ByteSpan in, uint8_t* plain, size_t plain_cap, size_t& plain_len, uint8_t* cipher, size_t cipher_cap, size_t& cipher_len) noexcept;
    bool encrypt(ByteSpan plain, uint8_t* cipher, size_t cipher_cap, size_t& cipher_len) noexcept;
};

// BufSize bounds the largest TLS record the adapter can pass in one
// piece; 16384 covers the TLS maximum, embedded deployments typically
// negotiate the max_fragment_length extension and shrink this.
template <typename Engine, typename RawTransport, size_t MaxConns, size_t BufSize = 4096> class TlsAdapter {
    // Published so Broker can static_assert against Traits.
    // The broker checks its Traits against whatever a transport
    // publishes, and this adapter is what it sees. Publishing MaxConns
    // alone would hide a raw transport with fewer slots: the broker
    // would hand out an index the raw transport refuses, and
    // StreamServerTransport answers Err::state by closing the fresh
    // socket. The narrower of the two is the real capacity.
    static constexpr size_t max_connections = narrower_capacity(MaxConns, transport_max_connections<RawTransport>::value);

    // send() encrypts a whole packet into cipher_, so BufSize bounds the
    // largest packet that can pass through the adapter — and then the
    // ciphertext goes to the raw transport's buffer, which bounds it
    // again. Publishing BufSize alone would have the broker check this
    // adapter's scratch buffer and never the ring the bytes land in.
    //
    // Still necessary rather than sufficient: ciphertext is larger than
    // plaintext by the record overhead, which neither number accounts
    // for, so a packet this check allows can still be refused.
    // What a packet may occupy before the engine adds its record
    // framing. Publishing BufSize itself would have Broker check a
    // number the ciphertext then exceeds, and encrypt() would refuse
    // every full-size packet — a refusal the broker reads as an abnormal
    // disconnect, which publishes the peer's will. Accounting for the
    // growth here turns that into a build failure instead.
    static constexpr size_t record_overhead = engine_record_overhead<Engine>::value;

    // Ciphertext has to fit the adapter's scratch and the wrapped
    // transport's buffer, so the narrower of the two is the real
    // ciphertext capacity. The overhead comes off that, not off BufSize:
    // subtracting first and narrowing after publishes the raw
    // transport's full buffer as plaintext capacity whenever it is the
    // tighter one, which is exactly the case this accounts for.
    static constexpr size_t cipher_capacity = narrower_capacity(BufSize, transport_out_buf_size<RawTransport>::value);
    static constexpr size_t out_buf_size = cipher_capacity - record_overhead;
    explicit TlsAdapter(RawTransport& raw) noexcept;
    Engine* engine(size_t ci) noexcept;
    bool send(size_t ci, ByteSpan plaintext);
    void close(size_t ci);

    // Write out whatever the engines are holding. A no-op for engines
    // that do not offer drain(), which are the ones that never buffer.
    //
    // Both failures here end the connection. A drain() refusal is a
    // fatal TLS error by the same rule as on_ciphertext(). A refused
    // write is worse than a dropped packet: the record has already left
    // the engine and cannot be put back, so the peer's stream would
    // resume mid-record. Reporting it from here is safe — this runs from
    // the driver's tick(), not from inside send(), so nothing is
    // iterating the broker's sessions.
    template <typename B> void drain_engines(B& broker);
    template <typename B> struct Driver {
        TlsAdapter& tls;
        B& broker;
        Err conn_open(size_t ci, uint32_t now_ms);
        void conn_closed(size_t ci);
        Err conn_data(size_t ci, ByteSpan cipher_in, uint32_t now_ms);
        void tick(uint32_t now_ms);
    };
    template <typename B> Driver<B> driver(B& broker) noexcept;
};
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/transports/tls_adapter.hpp)

## Umbrella header

### `minimosq/minimosq.hpp`

**Umbrella header for the portable core.**

Pulls in everything except the POSIX example transports (include
those explicitly from minimosq/transports/posix/ where available).

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/minimosq.hpp)

## Version

### `minimosq/version.hpp`

**Library version.**

The version exists in two places that must agree: project(minimosq
VERSION ...) in CMakeLists.txt, which is what find_package() and the
installed package version file report, and the macros below, which are
all a vendored copy of include/ carries. The release tarball ships the
headers on their own, so without this a vendored copy is
unidentifiable — nothing in the tree says which version it is.

Neither may drift, so CMake reads this header at configure time and
fails the build if the two disagree.

```cpp
#include <minimosq/version.hpp>
static_assert(MINIMOSQ_VERSION_AT_LEAST(1, 0, 0), "minimosq too old");
```

Macros rather than constants alone, because a version check has to work
in the preprocessor; the constexpr values below mirror them for code
that would rather not use macros.

<details><summary>Public declarations</summary>

```cpp
MINIMOSQ_VERSION_NUMBER(MINIMOSQ_VERSION_MAJOR, MINIMOSQ_VERSION_MINOR, MINIMOSQ_VERSION_PATCH) #define MINIMOSQ_VERSION_AT_LEAST(major, minor, patch) \ (MINIMOSQ_VERSION >= MINIMOSQ_VERSION_NUMBER(major, minor, patch)) #define MINIMOSQ_VERSION_STRINGIFY_(x) #x #define MINIMOSQ_VERSION_STRINGIFY(x) MINIMOSQ_VERSION_STRINGIFY_(x) #define MINIMOSQ_VERSION_STRING \ MINIMOSQ_VERSION_STRINGIFY(MINIMOSQ_VERSION_MAJOR) \ "." MINIMOSQ_VERSION_STRINGIFY(MINIMOSQ_VERSION_MINOR) "." MINIMOSQ_VERSION_STRINGIFY( \ MINIMOSQ_VERSION_PATCH) namespace minimosq;
```
</details>

[View source](https://github.com/subtilitas/minimosq-mqtt/blob/main/include/minimosq/version.hpp)

