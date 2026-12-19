# What is JSON-RPC 2.0?

> JSON-RPC 2.0 is a stateless, lightweight RPC protocol that uses JSON as its data format and is transport agnostic. MCP and A2A both use it.

Published: 2026-12-14
Fact-checked against sources: 2026-12-14
Tags: dev-tools
Canonical: https://plainreference.com/articles/what-is-json-rpc-2-0-protocol/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

JSON-RPC 2.0 is a stateless, lightweight remote procedure call (RPC) protocol that uses JSON as its data format. Per the specification, it is "transport agnostic in that the concepts can be used within the same process, over sockets, over http, or in many various message passing environments." You invoke a named method with JSON parameters, and the other side answers with a JSON result or a JSON error. It is designed, in the spec's own words, "to be simple".

The two agent protocols you may have met both sit on top of it. The [Model Context Protocol](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) documentation says "All messages between MCP clients and servers MUST follow the JSON-RPC 2.0 specification", and the [Agent2Agent (A2A) Protocol](https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/) documentation states that "JSON-RPC 2.0 is used as the payload format for all requests and responses" over HTTP(S). Learning JSON-RPC once explains a large part of how both protocols talk.

## Where the spec comes from

The JSON-RPC 2.0 specification lists an origin date of 2010-03-26 (based on the 2009-05-24 version), an update date of 2013-01-04, and the JSON-RPC Working Group as its author. It is a small document: the overview says "Primarily this specification defines several data structures and the rules around their processing", and it leaves the transport open: "It is transport agnostic in that the concepts can be used within the same process, over sockets, over http, or in many various message passing environments." Its MUST/MUST NOT/SHOULD/MAY keywords are defined by RFC 2119, and the JSON data format is the one described in RFC 4627.

JSON-RPC 2.0 Request objects and Response objects may not work with existing JSON-RPC 1.0 clients or servers. The spec notes the two versions are easy to tell apart: 2.0 always has a member named `jsonrpc` with the String value `"2.0"`, whereas 1.0 does not.

## A call in one exchange

A rpc call is represented by sending a Request object to a Server. It has four members:

- `jsonrpc`: MUST be exactly `"2.0"`.
- `method`: a String with the name of the method to invoke. Method names that begin with the word `rpc` followed by a period character (U+002E) are reserved for rpc-internal methods and extensions and MUST NOT be used for anything else.
- `params`: a structured value holding the parameter values. This member MAY be omitted.
- `id`: an identifier established by the Client, which must contain a String, Number, or NULL value if included. If it is not included, the call is assumed to be a notification. Numbers "SHOULD NOT contain fractional parts", and using NULL as a request id is discouraged by the spec.

The server replies with a single Response object containing `jsonrpc` (`"2.0"`), the same `id` as the request, and exactly one of `result` (required on success) or `error` (required on error). Both MUST NOT be included at the same time. From the specification's examples:

```jsonc
// --> sent to the server
{"jsonrpc": "2.0", "method": "subtract", "params": [42, 23], "id": 1}
// <-- sent back
{"jsonrpc": "2.0", "result": 19, "id": 1}
```

The spec's terminology: the Client is the origin of Request objects and the handler of Response objects; the Server is the reverse. One implementation can fill both roles at the same time. The words function, method and procedure "can be assumed to be interchangeable".

## Notifications: calls with no answer

A Notification is a Request object without an `id` member. It "signifies the Client's lack of interest in the corresponding Response object", and the Server MUST NOT reply to a Notification, including ones inside a batch. That also means notifications are not confirmable: the client never learns about errors such as "Invalid params" or "Internal error".

```jsonc
// --> a notification: no id, no reply
{"jsonrpc": "2.0", "method": "update", "params": [1, 2, 3, 4, 5]}
```

## Two ways to pass parameters

If present, parameters MUST be provided as a Structured value, in one of two styles:

- **by-position:** `params` is an Array containing the values in the order the server expects.
- **by-name:** `params` is an Object whose member names match the server's expected parameter names. The names MUST match exactly, including case; missing expected names MAY produce an error.

The same subtraction works both ways:

```jsonc
{"jsonrpc": "2.0", "method": "subtract", "params": {"subtrahend": 23, "minuend": 42}, "id": 3}
```

## Error codes you will actually see

When a call fails, the Response carries an `error` object with a Number `code`, a short `message` String, and an optional `data` value defined by the server. Codes from -32768 to -32000 are reserved for pre-defined errors. The spec defines five:

| Code | message | Meaning per the spec |
|---|---|---|
| -32700 | Parse error | Invalid JSON was received by the server |
| -32600 | Invalid Request | The JSON sent is not a valid Request object |
| -32601 | Method not found | The method does not exist or is not available |
| -32602 | Invalid params | Invalid method parameter(s) |
| -32603 | Internal error | Internal JSON-RPC error |

Codes -32000 to -32099 are reserved for implementation-defined server-errors; the remainder of the code space is available for application-defined errors. A call to a method that does not exist therefore answers `-32601`, and sending malformed JSON answers `-32700` with `"id": null`.

## Batching

To send several calls at once, the Client MAY send an Array filled with Request objects. The server should respond with an Array of the corresponding Response objects after all of the batch has been processed, and MAY process the batch as concurrent tasks and return responses in any order, so the client matches requests to responses by the `id` member. If the batch itself is not recognized as valid JSON, or as an Array with at least one value, the server returns a single Response object instead. For a batch made only of notifications, the server returns nothing at all rather than an empty Array.

## Common errors

- **`-32700 Parse error`:** the body is not valid JSON at all. The spec's example sends `{"jsonrpc": "2.0", "method": "foobar, "params": "bar", "baz]` and gets `-32700` back with `"id": null`, because the server cannot read an id from unparseable text.
- **`-32600 Invalid Request`:** valid JSON that is not a valid Request object. The spec's examples show it for `{"jsonrpc": "2.0", "method": 1, "params": "bar"}` (a non-String method), for an empty Array `[]`, and for an invalid batch such as `[1]`. The reply shape differs: `[]` comes back as a single Response object, while `[1]` comes back as an Array holding one Invalid Request response, because the outer Array itself parsed and the server answers per member.
- **`-32601 Method not found`:** a typo in `method`, or the server does not implement it.
- **`-32602 Invalid params`:** by-name parameter names that do not match the server's expected names exactly, including case.
- **A reply that never arrives:** you sent a notification. Without an `id`, the server MUST NOT reply.
- **Version confusion:** a 1.0-style message with no `"jsonrpc": "2.0"` member is not a valid 2.0 request; the presence of that member is how the two versions are distinguished.

## Why agent protocols picked it

The spec's pitch is that the protocol is stateless, light-weight and transport agnostic, with JSON as the data format. That fits protocols that carry structured messages over HTTP and want request/response correlation, notifications and typed errors without inventing their own envelope. MCP builds every client-server exchange on JSON-RPC 2.0 messages, and A2A uses it as the payload format of its JSON-RPC binding. If you can read a `{"jsonrpc": "2.0", "method": ..., "params": ..., "id": ...}` line and its reply, you can read the wire traffic of both.

## Sources

1. [JSON-RPC 2.0 Specification (jsonrpc.org)](https://www.jsonrpc.org/specification)
2. [MCP basics - Base Protocol (official docs)](https://modelcontextprotocol.io/specification/2026-07-28/basic)
3. [Core Concepts - A2A Protocol documentation](https://a2a-protocol.org/latest/topics/key-concepts/)

## Cite this page

PlainReference. "What is JSON-RPC 2.0?." Published 2026-12-14. https://plainreference.com/articles/what-is-json-rpc-2-0-protocol/
