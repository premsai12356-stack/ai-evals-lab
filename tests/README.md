
# Evaluation Tests

**Status:** Planned

## Purpose

This directory contains automated tests for evaluation utilities, schemas, graders, and deterministic business rules.

## Planned Test Categories

1. Dataset schema validation
2. Metric calculation tests using hand-checked examples
3. Deterministic rule tests
4. Edge-case and malformed-input tests
5. Regression tests for previously observed failures
6. Judge-output parsing and validation tests

## Testing Principles

- Keep tests reproducible.
- Include positive, negative, boundary, and malformed cases.
- Test the evaluator itself, not only the AI system.
- Record expected behaviour explicitly.
- A passing test suite validates only the code paths tested. It does not establish production AI reliability.

## Current Status

Test directory initialised. Test implementation not started.
