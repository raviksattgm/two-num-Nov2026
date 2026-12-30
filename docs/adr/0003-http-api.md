# ADR 0003: HTTP API contract

Status: Accepted

## Context
specs/add-numbers.md (v0.3) defines /add (AC-1..7) and /multiply (AC-8..18) and requires a health endpoint (NFR-2). Stack: JDK HttpServer, no other frameworks. Only /add and /health are implemented in App.java today.

## Decision
- All endpoints are GET only. Other methods return 405 {"error":"method not allowed"}.
- All responses are Content-Type application/json.
- Inputs are query params `a` and `b`, signed 64-bit whole numbers, parsed with Long.parseLong.
- GET /add?a=&b= -> 200 {"sum":<long>} (implemented).
- GET /multiply?a=&b= -> 200 {"product":<long>} (not yet implemented). The "product" field name is confirmed.
- Errors return 400 {"error":"<message>"}, JSON-escaped:
  - missing param: both numbers are required
  - invalid value: the value "<raw>" is not a valid whole number (a is checked before b)
  - overflow: the result is out of range (Math.addExact / Math.multiplyExact, never wrapped)
- Validation order: missing, then invalid a, then invalid b, then overflow.
- GET /health -> 200 {"status":"UP"} (implemented). The body is an implementation choice.

## Consequences
- One consistent error shape across all endpoints.
- /multiply needs a new handler that reuses App.java's parsing and error helpers, with a JUnit test per AC (ac8_... to ac18_...).
- Unspecified behaviours are current implementation and not guaranteed: leading "+", leading zeros, prefix path matching, repeated params.
- No authentication (spec decision 3).

## Alternatives considered
None. This ADR records the existing contract.
