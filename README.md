# javascript-calculator-precourse

A JavaScript-based string calculator implemented as the first assignment of the **Woowahan Tech Course (우아한테크코스)**.

This assignment focuses not only on implementing a working calculator but also on interpreting requirements, identifying edge cases, and developing a solution through a structured problem-solving process.

## Overview

The application extracts positive integers from an input string, splits them using specified delimiters, and returns their sum.

### Requirements

- Support comma (`,`) and colon (`:`) as default delimiters.
- Support custom delimiters defined between `//` and `\n` at the beginning of the input.
- Return `0` when the input is empty or contains no numbers.
- Throw an error with a message starting with `[ERROR]` when invalid input is provided.

### Examples

| Input | Output | Description |
|---|---:|---|
| `""` | `0` | Empty input |
| `"1,2"` | `3` | Comma delimiter |
| `"1,2:3"` | `6` | Multiple default delimiters |
| `"//;\n1;2;3"` | `6` | Custom delimiter |
| `"//?\n1?2?3"` | `6` | Custom delimiter |

## Problem Analysis & Approach

Before implementation, I broke down the requirements into smaller questions and considered different input scenarios to define the expected behavior.

### 1. Delimiter Rules

I analyzed how delimiters should be recognized and handled.

- Default delimiters: comma (`,`) and colon (`:`).
- Custom delimiters: characters defined between `//` and `\n`.
- Considered how custom delimiter declarations should be parsed and applied to the input.

### 2. Input Validation

I defined validation rules to distinguish valid numeric input from invalid input.

Key considerations included:

- How to handle negative numbers.
- How to handle characters that are neither numbers nor valid delimiters.
- How to handle malformed custom delimiter declarations.
- How to handle empty input or input without numbers.

Defining these cases before implementation helped separate input validation from the calculation logic.

### 3. Error Handling

Invalid input should throw an `Error` with a message starting with `[ERROR]`, as required by the assignment.

This ensures that invalid input is handled explicitly rather than silently producing an incorrect result.

## Implementation Approach

I approached the problem by separating input parsing, delimiter handling, validation, and calculation into distinct steps.

1. **Parse custom delimiters:** Identify custom delimiter declarations at the beginning of the input.
2. **Collect delimiters:** Combine default delimiters with custom delimiters.
3. **Normalize the input:** Convert recognized delimiters into a common separator.
4. **Split the input:** Extract individual numeric values into an array.
5. **Validate values:** Check that each extracted value follows the input rules.
6. **Calculate the sum:** Use `Array.reduce()` to calculate the total.

This approach keeps parsing and validation separate from the calculation logic, making each step easier to understand and maintain.

## Project Structure
- `src/`: Application source code, including input parsing, validation, and calculation logic.
- `__test__/`: Jest test cases for custom delimiter handling and error handling.

## Testing

Implemented Jest tests to verify core calculator behavior and error handling.

- **Custom Delimiter:** Verified that the calculator correctly processes input using a custom delimiter.
- **Error Handling:** Verified that negative number inputs trigger an error with the `[ERROR]` prefix.
- **Asynchronous Input Mocking:** Used Jest mocks to simulate user input through `MissionUtils.Console.readLineAsync`.
- **Output Verification:** Used Jest spies to verify that the expected calculation result is printed.

