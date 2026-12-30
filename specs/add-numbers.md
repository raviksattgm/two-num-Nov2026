# Spec: Add and multiply two numbers

Status: Draft (v0.3)
Owner: Business Analyst

## Summary
A web service that returns the sum (`/add`) or the product (`/multiply`) of two numbers supplied by the caller.

## User stories
- **US-1:** As an API client, I want to send two whole numbers and receive their sum, so that I can use the result in my application.
- **US-2:** As an API client, I want a clear error when my input is invalid, so that I can correct the request.
- **US-3:** As an API client, I want to send two whole numbers and receive their product, so that I can use the result in my application.

## Acceptance criteria

```gherkin
Feature: Add and multiply two numbers

  @AC-1
  Scenario: Add two positive integers
    When the client requests the sum of 2 and 3
    Then the response status is 200
    And the sum is 5

  @AC-2
  Scenario: Add negative integers
    When the client requests the sum of -7 and 4
    Then the response status is 200
    And the sum is -3

  @AC-3
  Scenario: Add zero
    When the client requests the sum of 0 and 0
    Then the response status is 200
    And the sum is 0

  @AC-4
  Scenario: Reject non-numeric input
    When the client requests the sum of "abc" and 3
    Then the response status is 400
    And the error message says the value "abc" is not a valid whole number

  @AC-5
  Scenario: Reject a missing number
    When the client requests a sum with only one number, 3
    Then the response status is 400
    And the error message says both numbers are required

  @AC-6
  Scenario: Reject a result that is too large
    When the client requests the sum of 9223372036854775807 and 1
    Then the response status is 400
    And the error message says the result is out of range

  @AC-7
  Scenario: Reject decimal input
    When the client requests the sum of 1.5 and 2
    Then the response status is 400
    And the error message says the value "1.5" is not a valid whole number

  @AC-8
  Scenario: Multiply two positive integers
    When the client requests the product of 2 and 3
    Then the response status is 200
    And the product is 6

  @AC-9
  Scenario: Multiply a negative and a positive integer
    When the client requests the product of -7 and 4
    Then the response status is 200
    And the product is -28

  @AC-10
  Scenario: Multiply by zero with a maximum-value operand
    When the client requests the product of 0 and 9223372036854775807
    Then the response status is 200
    And the product is 0

  @AC-11
  Scenario: Reject non-numeric input in multiplication
    When the client requests the product of "abc" and 3
    Then the response status is 400
    And the error message says the value "abc" is not a valid whole number

  @AC-12
  Scenario: Reject a missing number in multiplication
    When the client requests a product with only one number, 3
    Then the response status is 400
    And the error message says both numbers are required

  @AC-13
  Scenario: Reject decimal input in multiplication
    When the client requests the product of 1.5 and 2
    Then the response status is 400
    And the error message says the value "1.5" is not a valid whole number

  @AC-14
  Scenario: Reject a product that is too large
    When the client requests the product of 4294967296 and 4294967296
    Then the response status is 400
    And the error message says the result is out of range

  @AC-15
  Scenario: Reject a product that is too negative
    When the client requests the product of -4294967296 and 4294967296
    Then the response status is 400
    And the error message says the result is out of range

  @AC-16
  Scenario: Reject a product above the 64-bit maximum from a minimum-value operand
    When the client requests the product of -9223372036854775808 and -1
    Then the response status is 400
    And the error message says the result is out of range

  @AC-17
  Scenario: Multiply two large values that stay within range
    When the client requests the product of 3037000499 and 3037000499
    Then the response status is 200
    And the product is 9223372030926249001

  @AC-18
  Scenario: Multiply the 64-bit minimum by one
    When the client requests the product of -9223372036854775808 and 1
    Then the response status is 200
    And the product is -9223372036854775808
```

## Non-functional requirements
- **NFR-1:** Responses within 200 ms at the 95th percentile under light load.
- **NFR-2:** A health endpoint so the cloud platform can check the service is up.
- **NFR-3:** Runs within the cloud provider's free tier at expected demo traffic.

## Decisions (resolved open questions)
1. Whole numbers only; decimals are rejected (AC-7).
2. 64-bit signed integer range is sufficient; no arbitrary size.
3. Clients are the public internet; no authentication.

## Change log
- v0.1 (2026-11-22): initial draft.
- v0.2 (2026-11-22): resolved open questions (whole numbers, 64-bit range, public, no auth).
- v0.3 (2026-12-29): added multiplication (`/multiply`): summary, title, US-3, AC-8 to AC-18. Same validation and 64-bit overflow rules as `/add`.
